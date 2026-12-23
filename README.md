# SNUCODE for Android

SNUCODE ашиглан Android утсан дээрээ төсөл нээж, код засаж, AI загвартай харилцана.
Локал сервер болон веб интерфэйс нэг APK-д багтсан. Онлайн загвар ашиглахад интернэт шаардлагатай.

**[SNUCODE-Android.apk татах](https://github.com/snul-l/SNUCODE/releases/download/v1.0.2/SNUCODE-Android.apk)** · [SHA-256](https://github.com/snul-l/SNUCODE/releases/download/v1.0.2/SNUCODE-Android.apk.sha256)

Android 9+ · arm64-v8a · `app.snucode.android` · 1.0.2

| Нүүр | Төсөл нээх | Шинэ яриа | Яриа |
| --- | --- | --- | --- |
| ![Home](Home.png) | ![Open project](OpenProject.png) | ![New session](NewSession.png) | ![Session](Session.png) |

## Анхны хэрэглээ

1. APK-г суулгаад SNUCODE-ийг нээнэ. Анхны ачаалалт нэг минут орчим үргэлжилж болно.
2. Утасны файлуудтай ажиллах бол **Тохиргоо нээх → All files access** зөвшөөрөл өгнө. Энэ зөвшөөрөл утасны нийтлэг санах ойд өргөн хандах эрх олгоно. **Дараа** дарвал аппын дотоод ажлын хавтсыг ашиглана.
3. **All projects → Add project** цэсээр `/storage/emulated/0/SNUCODE` хавтсаа сонгоод **Select folder** дарна.
4. **New session** дарж загвараа сонгоод асуултаа илгээнэ.

## Эх кодоос бүтээх

[Эх кодын ZIP татах](SNUCODE-source-1.0.2.zip) · Архивт Android аппын эх код, вебийн 97 өөрчилсөн файл, build скриптүүд болон лиценз багтсан.

Windows дээр PowerShell 7, Git, Bun 1.4.4, Python 3, Android SDK (build-tools 36.0.0, platforms/android-37.0) болон Android Studio JBR шаардлагатай. SDK, JDK өөр замд байвал `ANDROID_HOME`, `JAVA_HOME` тохируулна.

```powershell
git clone https://github.com/snul-l/SNUCODE.git
Set-Location SNUCODE
Expand-Archive .\SNUCODE-source-1.0.2.zip -DestinationPath .\source
Set-Location .\source\SNUCODE
.\prepare.ps1
$env:SNUCODE_KEYSTORE_PASSWORD = Read-Host 'Signing password' -MaskInput
try {
    .\build.ps1
} finally {
    Remove-Item Env:SNUCODE_KEYSTORE_PASSWORD
}
```

`prepare.ps1` нь эх runtime-ийн SHA-256-г шалгаж, үндсэн эх кодын тогтсон хувилбарт `web/` доторх өөрчлөлтийг `packages/app` замаар хуулж, вебийг бүтээнэ. `build.ps1` нь Gradle ашиглахгүйгээр `dist/SNUCODE-Android.apk` үүсгэж, гарын үсгийг шалгана. Өөрийн түлхүүрээр бүтээсэн хувилбарт шилжихэд нийтэлсэн APK-г эхлээд устгах шаардлагатай тул хувийн өгөгдлөө урьдчилан нөөцөлнө.

- `app/src/app/snucode/android` дотор WebView, foreground service, runtime болон loopback проксигийн Java код бий.
- `web/src/brand.ts` дотор `BRAND_GITHUB_URL` хоосон үед аппын репогийн холбоосууд нуугдана.
- `.upstream/`, `runtime/`, `app/assets/webui/` нь дотоод build хийхэд үүснэ. Гарын үсгийн түлхүүрээ `keystore/` дотор тусад нь хамгаална.
- Локал прокси `127.0.0.1:38473` хаягийг ашиглана. Порт завгүй үед сул порт сонгоно. `lc_proxy` cookie байхгүй хүсэлтэд HTTP 403 буцаана.
- Энэ хувилбарт WebView debugging идэвхтэй. Зөвхөн итгэдэг компьютерт USB debugging зөвшөөрнө.

## Эх сурвалж ба лиценз

[MIT лиценз](LICENSE-LarpCode.txt) · [Вебийн суурь эх код](https://github.com/JeelsBoobz/LarpCode/tree/e86c491085d895a2c336d5dc7fe19d53c75ebb66) · [Android ARM64 runtime v1.0.2](https://github.com/JeelsBoobz/LarpCode/releases/tag/v1.0.2) · [LarpCode](https://github.com/Tazmyan/LarpCode)
