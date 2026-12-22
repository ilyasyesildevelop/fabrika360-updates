# Fabrika360 güncelleme yayınları

Mobil uygulamalar `version.json` dosyasındaki **latestVersionCode**, **latestVersionName** ve **apkUrl** alanlarıyla güncelleme kontrolü yapar. Kaynak URL olarak GitHub **Contents API** kullanılır; JSON gövdesi bazen doğrudan, bazen base64 olarak gelir (`UpdateService.kt` ikisini de destekler).

## Dizin

| Uygulama | Dosya | UPDATE_INFO_URL (Fabrika360Suite)
|---------|-------|-----------------------------------
| Vardiya 360 | `vardiya360/version.json` | `.../repos/ilyasyesildevelop/fabrika360-updates/contents/vardiya360/version.json?ref=master` |
| Üretim 360 | `uretim360/version.json` | `.../contents/uretim360/version.json?ref=master` |
| Performans 360 | `performans360/version.json` | `.../contents/performans360/version.json?ref=master` |
| El Emeği 360 | `elemegi360/version.json` | El Emeği uygulamasının kendi güncelleme servisi |

## version.json şeması

    {
      "latestVersionCode": 8,
      "latestVersionName": "26.04.3.8",
      "apkUrl": "https://github.com/ilyasyesildevelop/fabrika360-updates/releases/download/EK_ETIKET/APK_ADI.apk"
    }

- **latestVersionCode**: Android versionCode; uygulamadaki değerden büyükse "yeni sürüm" sayılır.
- **apkUrl**: GitHub Releases altındaki doğrudan indirme linki (`/releases/download/`).

## Masaüstü (Desktop)

`Fabrika360Desktop/latest.json` mobil dosyalardan bağımsızdır:

    {
      "version": "26.12.18",
      "downloadUrl": "https://github.com/ilyasyesildevelop/fabrika360-updates/releases/download/desktop-v26.12.18/Fabrika360-Portable-26.12.18.exe",
      "fileName": "Fabrika360-Portable-26.12.18.exe",
      "notes": "Sürüm notu"
    }

## Yeni APK (aynı sürüm, yeni ikili)

Kod düzelttiniz ama versionCode **artmadıysa**: yalnızca release altındaki APK'yı aynı adla yenileyin - apkUrl aynı kalır, version.json commit gerekmez.

    .\scripts\publish-mobile.ps1

Dosyalar başka klasördeyse:

    .\scripts\publish-mobile.ps1 `
      -VardiyaApk "C:\build\Vardiya360Mobil-v26.04.4.5-release.apk" `
      -PerformansApk "C:\build\Performans360-v26.04.4.2-release.apk" `
      -UretimApk "C:\build\Uretim360-v26.04.4.2-release.apk"

Önkoşul: GitHub CLI ve `gh auth login`.

## Yeni sürüm (versionCode / versionName artışı)

1. İlgili uygulamanın `app/build.gradle.kts` dosyasında versionCode ve versionName artırın; release APK üretin.
2. GitHub'da **yeni release** oluşturun; etiket adı version.json içindeki apkUrl ile **birebir** uyumlu olsun.
   - Örnek etiketler: `vardiya-v26.04.4.5`, `performans-v26.04.4.2`, `uretim-v26.04.4.2`, `elemegi-v26.12.1`
3. APK'yı bu release'e yükleyin (asset adı apkUrl son segmentiyle aynı olmalı).
4. Bu repoda ilgili version.json dosyasını güncelleyip `master`'a push edin.

Örnek:

    gh release create vardiya-v26.04.4.5 "Vardiya360Mobil-v26.04.4.5-release.apk" --repo ilyasyesildevelop/fabrika360-updates
    gh release upload vardiya-v26.04.4.5 "...\Vardiya360Mobil-v26.04.4.5-release.apk" --repo ilyasyesildevelop/fabrika360-updates

Ardından `vardiya360/version.json` içinde latestVersionCode, latestVersionName ve yeni apkUrl satırını güncelleyip commit/push.
