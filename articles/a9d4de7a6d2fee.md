---
title: "管理者権限を持たない標準ユーザーに対しても Intune と Winget を使ってアプリケーションを配布したい"
emoji: "📝"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Intune", "Windows", "Winget"]
published: true
---

## はじめに注意点

:::message
ここに書かれている方法は、先に以下を端末にインストールする必要があります。

- PowerShell 7
  - [こちら](https://zenn.dev/shimosyan/articles/2f34f66d1d5b9a)を参照のこと
:::

:::message
Intune と Winget を組み合わせてアプリケーションを配布する方法は Winget プロジェクトでも議論の最中にあります。そのため仕様は変わる可能性があります。

また独自調査のため誤った説明が入っている可能性があります。

:::

:::message
AutoPilot の登録状態ページ（EnrollmentStatusPage、ESP）について。

システムコンテキスト向けのインストールで使える可能性があります。

:::

## これは何？

Intune で Windows 端末に対してアプリケーションを配布する作業、とてもめんどくさいです。

https://zenn.dev/shimosyan/articles/2f34f66d1d5b9a

こちらの記事でも書いたとおり、ある程度共通化・簡略化をしてアプリケーションを配布を実現したいです。
その方法の 1 つとして Microsoft 公式のパッケージマネージャーである Winget と組み合わせる方法があります。

## 今回の課題

Intune と Winget を組み合わせれば、アプリケーションの配布をいい感じに共通化できそうですよね。

ただし、WinGet は誰の権限でインストーラーを動かすかが問題になります……。

特に、管理者権限を持たない標準ユーザーが使う端末に配布する場合注意が必要です。

通常、WinGet と Intune を組み合わせるとき、Intune の「インストールの処理」で`ユーザー`を指定することが推奨されています。この場合、サインインしているユーザーのコンテキストで処理が動きます。

一方、インストーラーが管理者権限を必要とする場合、標準ユーザーに UAC の承認を求める形では Intune で配布できません。

https://learn.microsoft.com/ja-jp/intune/app-management/deployment/add-win32

今回やりたいのは、標準ユーザーに管理者権限を付与せずに、管理者権限が必要なアプリケーションを配布することです。

そのためには、Intune の「インストールの処理」にて`システム`を指定する必要がありますが……。

## Winget をシステムコンテキストで実行させるには

Intune で`システム`を指定すると、Windows の`LocalSystem`アカウントで処理が動く「システムコンテキスト」として動作します。

しかし、普段 winget install で使っているコマンドは、本来ユーザーコンテキスト向けで相性がよくありません。

そこで、システムコンテキスト向けでは`Microsoft.WinGet.Client`という PowerShell モジュールを使います。

https://learn.microsoft.com/ja-jp/windows/package-manager/winget/troubleshooting#system-context

そこで、ここではどちらに対しても`Microsoft.WinGet.Client`を使用するいいとこどりを目指してみます。

## Microsoft.WinGet.Client を配布する設定を Intune に追加

下記のスクリプトを作成して `.intunewin` 形式にパッケージングしてください。ファイル名、ファイル形式は以下で作成してください。

- ファイル名：`powershell7_winget_module.ps1`
- 文字コード：`UTF-8`
- 改行コード：`CRLF`

```powershell
param([switch]$Uninstall)

$ErrorActionPreference = 'Stop'

$module = @{
    Name  = 'Microsoft.WinGet.Client'
    Scope = 'AllUsers'
}

if ($Uninstall) {
    # With no version constraint, Uninstall-PSResource removes all versions in AllUsers.
    Uninstall-PSResource @module -Confirm:$false
} else {
    # PSResourceGet resolves the latest stable release when no version is specified.
    Install-PSResource @module -Repository PSGallery -TrustRepository
}

```

生成された `.intunewin` を新規 **Windows アプリ (Win32)** として以下の通りに登録してください。

| 設定 | 値 |
| --- | --- |
| インストール コマンド | `"C:\Program Files\PowerShell\7\pwsh.exe" -NoProfile -NonInteractive -File ".\powershell7_winget_module.ps1"` |
| アンインストール コマンド | `"C:\Program Files\PowerShell\7\pwsh.exe" -NoProfile -NonInteractive -File ".\powershell7_winget_module.ps1" -Uninstall` |
| インストールの処理 | システム |
| 要件 | PowerShell 7 を Intune から配布している場合、アーキテクチャと最小 OS を PowerShell 7 に合わせる |
| 検出規則 | パス: `C:\Program Files\PowerShell\Modules`, ファイルまたはフォルダ: `Microsoft.WinGet.Client` |
| 依存関係 | PowerShell 7 を Intune から配布している場合、PowerShell 7 を追加 |

## Winget 配布用スクリプトの作成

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

function Invoke-WinGetPackageOperation {
    param(
        [string]$Operation,
        [string]$PackageId,
        [switch]$SystemScope
    )

    if ($PSVersionTable.PSVersion.Major -lt 7) {
        throw 'WinGet package operations require PowerShell 7 (pwsh.exe) and Microsoft.WinGet.Client.'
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
        if ($SystemScope) {
            $parameters.Scope = 'System'
        }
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
    $exitCode = Invoke-WinGetPackageOperation -Operation $operation -PackageId $applicationId -SystemScope:$system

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

Intune の検出ルールでスクリプトを書いて Winget コマンドでインストールの有無を検出することは技術的に可能です。

- 文字コード：`UTF-8`
- 改行コード：`CRLF`

```powershell
# Please enter the WinGet app ID for $applicationId.
$applicationId = ''

$pwsh = Join-Path $env:ProgramFiles 'PowerShell\7\pwsh.exe'
if (-not (Test-Path -LiteralPath $pwsh -PathType Leaf)) {
    exit 0
}

$result = & $pwsh -NoProfile -NonInteractive -OutputFormat Text -Command {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'

    Import-Module Microsoft.WinGet.Client
    $package = Get-WinGetPackage -Id $applicationId -MatchOption Equals

    if ($package) {
        'WinGetPackageDetected'
    }
} *>&1

if ($LASTEXITCODE -ne 0) {
    exit 1
}

if ($result -contains 'WinGetPackageDetected') {
    Write-Output 'Installed'
}
exit 0
```

いろいろデバッグしにくいところなので素直にファイルの有無で検出した方が良いかも。

## 依存関係

PowerShell 7 及び `Microsoft.WinGet.Client` を Intune から配っている場合はこれらを依存先に指定してください。

## 割り当て

デバイスコンテキストで動かすなら「すべてのデバイス」or「EntraID のデバイスグループ」で、
ユーザーコンテキストで動かすなら「すべてのユーザー」or「EntraID のユーザーグループ」がオススメです。

## アプリを自動更新したい場合

このあたりを使うと良いと思います。

https://github.com/Romanitho/Winget-AutoUpdate

## 最後に

というわけで、Intune と Winget を組み合わせて標準ユーザーの Windows 端末に対してアプリケーションの配布を実現するための解決策を紹介しました。

記載した内容について何かありましたら、記事コメントか X/Twitter までご連絡ください。
