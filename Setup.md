本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## 建立翻譯設定檔

### 來源

<b style="font-weight:normal;" id="docs-internal-guid-212e1ab0-7fff-f39f-79c6-78ab143a9746"><div dir="ltr" style="margin-left:0pt;" align="left">
來源 | https://github.com/bitwarden/mobile
-- | --
分支(branch) | master
提交(commit) | 827fbbc9ce67cab0660e5d28d401ab7f75296c29
版本 | 2023.12.0
日期 | 2023/12/05
</div></b>

### Weblate 元件

<b style="font-weight:normal;" id="docs-internal-guid-13b6df45-7fff-69ef-0d3b-f58ce8edced2"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | mobile-app
-- | --
檔案格式 | .NET 資源檔
檔案遮罩 | src/App/Resources/AppResources.*.resx
單語言的基底語言檔 | src/App/Resources/AppResources.resx
語言篩選 | ^(zh-Hant)$
</div></b>

<b style="font-weight:normal;" id="docs-internal-guid-3250196d-7fff-868a-df98-be5159dc75e7"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | mobile-apple
-- | --
檔案格式 | .NET 資源檔
檔案遮罩 | store/apple/*/copy.resx
單語言的基底語言檔 | store/apple/en/copy.resx
語言篩選 | ^(zh-Hant)$
</div></b>

<b style="font-weight:normal;" id="docs-internal-guid-d538ff86-7fff-a13a-76bd-dd7f955b745a"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | mobile-google
-- | --
檔案格式 | .NET 資源檔
檔案遮罩 | store/google/*/copy.resx
單語言的基底語言檔 | store/google/en/copy.resx
語言篩選 | ^(zh-Hant)$
</div></b>

<b style="font-weight:normal;" id="docs-internal-guid-1d9b5e37-7fff-c29a-f75a-cb861a5c63a1"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | mobile-watchos
-- | --
檔案格式 | iOS 字串 (UTF-8)
檔案遮罩 | src/watchOS/bitwarden/bitwarden WatchKit Extension/Localization/*.lproj/Localizable.strings
單語言的基底語言檔 | src/watchOS/bitwarden/bitwarden WatchKit Extension/Localization/en.lproj/Localizable.strings
語言篩選 | ^(zh-Hant)$
</div></b>

### 建立Demo測試

下載專案
```
git clone https://github.com/bitwarden/mobile.git
```

在Mac上安裝Visual Studio 2022與Android Studio
```
https://visualstudio.microsoft.com/zh-hant/vs/mac/
https://developer.android.com/studio?hl=zh-tw
```

修改Bundle Identifier
```
修改 iOS.Autofill、iOS、iOS Extension、iOS Shred Extension裡面Info.plist的Bundle Identifier數值改為自己所申請的Bundle Identifier。
```

修改程式內Hard code的 Bundle Identifier
```
修改iOSCoreHelpers.cs檔案中下列變數設定
AppId、AppAutofillId、AppExtensionId、AppGroupId、AccessGroup
```

編譯及Android模擬器上執行測試
```
在Visual Studio的 Debug Target選項選擇 Android > Debug > 目標模擬器
```

編譯及iPhone模擬器上執行測試
```
在Visual Studio的 Debug Target選項選擇 iOS> iPhomeSimulator > 目標模擬器
```