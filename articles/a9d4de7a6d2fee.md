---
title: "標準ユーザーに対して Microsoft Intune と Winget を組み合わせアプリケーション配布を実現させたい"
emoji: "📝"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Intune", "Windows", "Winget"]
published: true
---

## はじめに注意点

:::message
ここに書かれている方法は、先に以下を端末にインストールする必要があります。

- 最新の Winget（プリインストールされたバージョンは NG）
- PowerShell 7
  - [こちら](https://zenn.dev/shimosyan/articles/2f34f66d1d5b9a)を参照のこと
- PowerShell 7 のモジュール`Microsoft.WinGet.Client`

:::

:::message
Intune と Winget を組み合わせてアプリケーションを配布する方法は Winget プロジェクトでも議論の最中にあります。そのため仕様は変わる可能性があります。

また独自調査のため誤った説明が入っている可能性があります。

:::

:::message
この Winget を使った方法は AutoPilot の登録状態ページ（EnrollmentStatusPage、ESP）で利用できません。

登録状態ページでアプリケーションをインストールしたい場合は MSI を使ったインストールを検討ください。
@[card](https://zenn.dev/shimosyan/articles/2f34f66d1d5b9a)
:::

## これは何？

Intune で Windows 端末に対してアプリケーションを配布する作業、とてもめんどくさいです。

https://zenn.dev/shimosyan/articles/2f34f66d1d5b9a

こちらの記事でも書いたとおり、ある程度共通化・簡略化をしてアプリケーションを配布を実現したいです。
その方法の 1 つとして Microsoft 公式のパッケージマネージャーである Winget と組み合わせる方法があります。

## 今回の課題

Intune と Winget を組み合わせれば、アプリケーションの配布をいい感じに共通化できそうですよね。

ただ、標準ユーザーが使う端末に配布する場合注意が必要です。

誰の権限でインストーラーを動かすかが問題になります……。

Intune の「インストールの処理」で`ユーザー`を指定すると、サインインしているユーザーのコンテキストで処理が動きます。

一方、インストーラーが管理者権限を必要とする場合、標準ユーザーに UAC の承認を求める形では Intune で配布できません。

https://learn.microsoft.com/ja-jp/intune/app-management/deployment/add-win32

今回やりたいのは、標準ユーザーに管理者権限を付与せずに、管理者権限が必要なアプリケーションを配布することです。

そこで、Intune の「インストールの処理」には`システム`を指定します。

## Winget をシステムコンテキストで実行させるには

Intune で`システム`を指定すると、Windows の`LocalSystem`アカウントで処理が動きます。

しかし、普段 winget install で使っているコマンドは、本来ユーザーコンテキスト向けです。

そこで、システムコンテキスト向けでは`Microsoft.WinGet.Client`という PowerShell モジュールを使います。

https://learn.microsoft.com/ja-jp/windows/package-manager/winget/troubleshooting#system-context

## スクリプトの作成

下記のスクリプトを作成して `.intunewin` 形式にパッケージングしてください。ファイル名、ファイル形式は以下で作成してください。

- ファイル名：`winget.ps1`
- 文字コード：`UTF-8`
- 改行コード：`CRLF`

```powershell
param(
    [switch]$install,
    [switch]$uninstall,
    [switch]$user,
    [switch]$system,
    [string]$applicationId = '',
    [switch]$isDebug
)

$ProgressPreference = 'SilentlyContinue'
$script:fileLoggingEnabled = $isDebug.IsPresent
$script:logFile = $null

function Write-Log {
    param([string]$Message)

    Write-Host $Message
    if (-not $script:fileLoggingEnabled) {
        return
    }

    try {
        if (-not $script:logFile) {
            $logDirectory = 'C:\IntuneLog'
            New-Item -ItemType Directory -Path $logDirectory -Force -ErrorAction Stop | Out-Null
            $script:logFile = Join-Path $logDirectory "winget_$(Get-Date -Format 'yyyyMMdd_HHmmss')_$PID.log"
        }

        foreach ($line in $Message -split '\r?\n') {
            "$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss') - $line" |
                Out-File -LiteralPath $script:logFile -Append -ErrorAction Stop
        }
    } catch {
        $script:fileLoggingEnabled = $false
        Write-Warning "Could not write the WinGet log in C:\IntuneLog. $($_.Exception.Message)" -WarningAction Continue
    }
}

function Invoke-WinGetCli {
    param(
        [string]$Executable,
        [string]$Arguments,
        [int]$TimeoutMilliseconds = -1
    )

    $startInfo = [System.Diagnostics.ProcessStartInfo]::new()
    $startInfo.FileName = $Executable
    $startInfo.Arguments = $Arguments
    $startInfo.UseShellExecute = $false
    $startInfo.CreateNoWindow = $true
    $startInfo.RedirectStandardOutput = $true
    $startInfo.RedirectStandardError = $true
    $startInfo.StandardOutputEncoding = [System.Text.Encoding]::UTF8
    $startInfo.StandardErrorEncoding = [System.Text.Encoding]::UTF8

    $process = [System.Diagnostics.Process]::Start($startInfo)
    try {
        # Read both streams concurrently so neither pipe can block the process.
        $stdout = $process.StandardOutput.ReadToEndAsync()
        $stderr = $process.StandardError.ReadToEndAsync()
        if (-not $process.WaitForExit($TimeoutMilliseconds)) {
            $process.Kill()
            throw "winget $Arguments timed out."
        }
        [pscustomobject]@{
            ExitCode = $process.ExitCode
            Output = $stdout.GetAwaiter().GetResult().Trim()
            ErrorOutput = $stderr.GetAwaiter().GetResult().Trim()
        }
    } finally {
        $process.Dispose()
    }
}

function Invoke-WinGetUser {
    param([string]$Operation, [string]$PackageId)

    $updateMessage = 'Update or register Microsoft App Installer for this user, then retry.'
    if ([string]::IsNullOrWhiteSpace($env:LOCALAPPDATA)) {
        throw "LOCALAPPDATA is unavailable for the current user. $updateMessage"
    }

    $wingetExe = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps\winget.exe'
    if (-not (Test-Path -LiteralPath $wingetExe -PathType Leaf)) {
        throw "WinGet executable was not found at '$wingetExe'. $updateMessage"
    }
    Write-Log "WinGet path: $wingetExe"

    $flags = @('--exact', '--silent', '--disable-interactivity', '--accept-source-agreements')
    if ($Operation -eq 'install') {
        $flags += '--accept-package-agreements'
    }

    try {
        $version = Invoke-WinGetCli -Executable $wingetExe -Arguments '--version' -TimeoutMilliseconds 30000
        if ($version.ExitCode -ne 0 -or -not $version.Output) {
            throw "winget --version failed (exit code $($version.ExitCode)). $($version.Output) $($version.ErrorOutput)"
        }
        Write-Log "WinGet version: $($version.Output)"

        $help = Invoke-WinGetCli -Executable $wingetExe -Arguments "$Operation --help" -TimeoutMilliseconds 30000
        if ($help.ExitCode -ne 0) {
            throw "WinGet $($version.Output) could not show help for '$Operation' (exit code $($help.ExitCode)). $($help.ErrorOutput)"
        }

        $missingOptions = @(
            foreach ($option in (@('--id') + $flags)) {
                $optionPattern = '(?m)^[ \t]*(?:-\S,[ \t]*)?' + [regex]::Escape($option) + '(?=[\s,]|$)'
                if ($help.Output -notmatch $optionPattern) {
                    $option
                }
            }
        )
        if ($missingOptions.Count -gt 0) {
            throw "WinGet $($version.Output) does not support the required options for '$Operation': $($missingOptions -join ', ')."
        }
    } catch {
        throw "WinGet compatibility check failed. $($_.Exception.Message) $updateMessage"
    }

    # Quote the package ID as a single Windows command-line argument.
    $escapedId = $PackageId -replace '(\\*)"', '$1$1\"' -replace '(\\+)$', '$1$1'
    $arguments = '{0} --id "{1}" {2}' -f $Operation, $escapedId, ($flags -join ' ')
    $result = Invoke-WinGetCli -Executable $wingetExe -Arguments $arguments
    if ($result.Output) {
        Write-Log $result.Output
    }
    if ($result.ErrorOutput) {
        Write-Log $result.ErrorOutput
    }

    return $result.ExitCode
}

function Invoke-WinGetSystem {
    param([string]$Operation, [string]$PackageId)

    if ($PSVersionTable.PSVersion.Major -lt 7) {
        throw "'-system' requires PowerShell 7 (pwsh.exe) for Microsoft.WinGet.Client."
    }

    try {
        $module = Import-Module -Name Microsoft.WinGet.Client -PassThru -ErrorAction Stop
    } catch {
        throw "Could not load Microsoft.WinGet.Client. Install or update it for all users in PowerShell 7. $($_.Exception.Message)"
    }
    Write-Log "Microsoft.WinGet.Client version: $($module.Version)"

    $parameters = @{
        Id = $PackageId
        MatchOption = 'Equals'
        Mode = 'Silent'
        Confirm = $false
        ErrorAction = 'Stop'
    }
    if ($Operation -eq 'install') {
        $commandName = 'Install-WinGetPackage'
        $parameters.Scope = 'System'
    } else {
        $commandName = 'Uninstall-WinGetPackage'
    }

    try {
        $command = Get-Command -Name "Microsoft.WinGet.Client\$commandName" -ErrorAction Stop
        $missingParameters = @($parameters.Keys | Where-Object { -not $command.Parameters.ContainsKey($_) })
        if ($missingParameters.Count -gt 0) {
            throw "$commandName is missing required parameters: $($missingParameters -join ', ')."
        }
        $version = Microsoft.WinGet.Client\Get-WinGetVersion -ErrorAction Stop
        if (-not $version) {
            throw 'Get-WinGetVersion did not return a version.'
        }
        Write-Log "WinGet version: $version"
    } catch {
        throw "WinGet compatibility check failed. $($_.Exception.Message) Update Microsoft App Installer and Microsoft.WinGet.Client, then retry."
    }

    foreach ($agreementParameter in 'AcceptSourceAgreements', 'AcceptPackageAgreements') {
        if ($command.Parameters.ContainsKey($agreementParameter)) {
            $parameters[$agreementParameter] = $true
        }
    }
    $result = & $command @parameters

    if ($null -eq $result) {
        throw "$commandName did not return a result."
    }
    if ($result.Status -ne 'Ok') {
        $errorCode = $result.ExtendedErrorCode.HResult
        Write-Log "WinGet $Operation failed (status: $($result.Status), HRESULT: $errorCode)."
        if ($errorCode) {
            return $errorCode
        }
        return 1
    }
    if ($result.RebootRequired) {
        Write-Log 'WinGet completed successfully. A restart is required.'
        return 3010
    }
    return 0
}

try {
    if ([string]::IsNullOrWhiteSpace($applicationId)) {
        throw "'-applicationId' must be entered."
    }
    if ([bool]$install -eq [bool]$uninstall) {
        throw "Specify exactly one of '-install' or '-uninstall'."
    }
    if ([bool]$user -eq [bool]$system) {
        throw "Specify exactly one of '-user' or '-system'."
    }

    $identity = [System.Security.Principal.WindowsIdentity]::GetCurrent()
    try {
        if ($system -and -not $identity.IsSystem) {
            throw "'-system' requires the LocalSystem account. Set the Intune install behavior to System."
        }
        if ($user -and $identity.IsSystem) {
            throw "'-user' requires a user account. Set the Intune install behavior to User."
        }
    } finally {
        $identity.Dispose()
    }

    $operation = if ($install) { 'install' } else { 'uninstall' }
    Write-Log "WinGet $operation for '$applicationId' (system mode: $system, PowerShell: $($PSVersionTable.PSVersion))"
    $exitCode = if ($system) {
        Invoke-WinGetSystem -Operation $operation -PackageId $applicationId
    } else {
        Invoke-WinGetUser -Operation $operation -PackageId $applicationId
    }

    Write-Log "WinGet $operation exit code: $exitCode"
    exit $exitCode
} catch {
    Write-Log "ERROR: $($_.Exception.Message)"
    Write-Error -ErrorRecord $_ -ErrorAction Continue
    exit 1
} finally {
    Write-Log '=== SCRIPT END ==='
}

```

## Intune の配布設定

上記スクリプトを格納した `.intunewin` ファイルを Intune にアップロードします。

配布設定は以下のように設定します。

### インストールコマンドおよびアンインストールコマンド

下記文字列を入力します。一部書き換えないといけない箇所があるので下表から置き換えてください。

```sh
"C:\Program Files\PowerShell\7\pwsh.exe" -NoProfile -NonInteractive -File ".\winget.ps1" $mode $context -applicationId "id"
```

|コマンド内の文字列|置き換える値|
|---|---|
|`$mode`|`-install` または `-uninstall` どちらかを入力します。入力した値によってインストールまたはアンインストールのモードが変わります。|
|`$context`|`-user` または `-system` どちらかを入力します。入力した値によってユーザーコンテキストまたはシステムコンテキストのモードが変わります。|
|`id`|Winget で処理したいアプリケーションを指定する ID|

以下はサンプルです。

|やりたいこと|コマンド例|
|---|---|
|Google Chrome をシステムコンテキストでインストール|`"C:\Program Files\PowerShell\7\pwsh.exe" -NoProfile -NonInteractive -File ".\winget.ps1" -install -system -applicationId "Google.Chrome"`|
|Google Chrome をシステムコンテキストでアンインストール|`"C:\Program Files\PowerShell\7\pwsh.exe" -NoProfile -NonInteractive -File ".\winget.ps1" -install -system -applicationId "Google.Chrome"`|

:::message

`C:¥Program Files` 以下にインストールされるアプリケーションはシステムコンテキスト、`C:¥Users¥○○¥AppData` 以下にインストールされるアプリケーションはユーザーコンテキストで動作させるのがオススメです。

:::

:::message
コマンドの末尾に `-isDebug` オプションをつけると `C:¥IntuneLog` ディレクトリ内に実行ログが出力されます。

:::

## 検出規則

Intune の検出ルールでスクリプトを書いて Winget コマンドでインストールの有無を検出することは技術的に可能ですが、いろいろデバッグしにくいところなので素直にファイルの有無で検出した方が良いかも。

## 割り当て

デバイスコンテキストで動かすなら「すべてのデバイス」or「EntraID のデバイスグループ」で、
ユーザーコンテキストで動かすなら「すべてのユーザー」or「EntraID のユーザーグループ」がオススメです。

## 最後に

というわけで、Intune と Winget を組み合わせて標準ユーザーの Windows 端末に対してアプリケーションの配布を実現するための解決策を紹介しました。

記載した内容について何かありましたら、記事コメントか X/Twitter までご連絡ください。
