<div dir="rtl">

# المصادر والتصحيح

الريبو ده بيشرح حاجات ناس كتير هتعتمد عليها في شغلها وفي الانترفيوهات بتاعتها. عشان كده **أي معلومة تيك فيه لازم يكون ليها مصدر**، وأي غلط بيتصلّح وبيتسجّل.

## المصادر بالترتيب

لما نيجي نتأكد من معلومة، بنمشي بالترتيب ده:

| الترتيب | المصدر | أمثلة |
| --- | --- | --- |
| 1 | **الدوكس الرسمية** (الشرح اللي الشركة نفسها بتكتبه) | [Android Developers](https://developer.android.com) · [AOSP](https://source.android.com) · [Apple Developer](https://developer.apple.com/documentation) · [Flutter](https://docs.flutter.dev) · [Dart](https://dart.dev) |
| 2 | **المعايير** (الورق الرسمي اللي بيحدد البروتوكولات زي اللي بتشغّل النت) | [IETF RFCs](https://www.rfc-editor.org) |
| 3 | **الكود المفتوح نفسه** | [AOSP code](https://cs.android.com) · [Flutter](https://github.com/flutter/flutter) |
| 4 | **كلام المهندسين اللي عملوا الحاجة** | [Android Developers Blog](https://android-developers.googleblog.com) · [WWDC](https://developer.apple.com/videos/) |

**دول مش مصدر لوحدهم:**

- المقالات على ميديام، وأي مدونة شخصية.
- ستاك أوفرفلو.
- الفيديوهات والكورسات.
- شات جي بي تي، وأي أداة ذكاء اصطناعي.

ممكن تبدأ منهم البحث، بس المعلومة ما تتكتبش في الريبو غير لما تتأكد من مصدر من الأربعة اللي فوق.

## المصدر بيتكتب إزاي

- **جنب المعلومة**، أو في قسم «جبنا الكلام ده منين» في آخر الشابتر، ومعاه المعلومة اللي جت منه.
- **لو المعلومة بتختلف من إصدار لإصدار:** الإصدار بيتكتب، زي «من أندرويد 12» أو «من آي أو إس 17».
- **كل شابتر في آخره تاريخ آخر مراجعة.** الدوكس الرسمية بتتغيّر، فلازم نعرف المعلومة اتأكدت إمتى.

## لما المصادر تختلف

- **الدوكس الرسمية بتكسب** أي مصدر تحتها.
- **لو الدوكس مختلفة مع الكود نفسه:** بنكتب الاتنين، وبنوضّح الفرق.
- **لو مفيش مصدر رسمي بيحسم:** بنكتب إن المعلومة مش مؤكدة، أو ما بنكتبهاش خالص.

## المراجع الأساسية

الصفحات الرسمية دي هي الأساس اللي المنهج ماشي عليه:

- **أندرويد:**
  - [Application fundamentals](https://developer.android.com/guide/components/fundamentals)
  - [Processes and app lifecycle](https://developer.android.com/guide/components/activities/process-lifecycle)
  - [Handle configuration changes](https://developer.android.com/guide/topics/resources/runtime-changes)
  - [Processes and threads](https://developer.android.com/guide/components/processes-and-threads)
  - [AOSP Core Topics](https://source.android.com/docs/core)
  - [ART](https://source.android.com/docs/core/runtime)
  - [Graphics](https://source.android.com/docs/core/graphics)
  - [File-based encryption](https://source.android.com/docs/security/features/encryption/file-based)
  - [Network access and battery](https://developer.android.com/develop/connectivity/network-ops/network-access-optimization)
  - [Background work](https://developer.android.com/develop/background-work)
  - [Doze and App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby)
  - [App Links](https://developer.android.com/training/app-links)
  - [WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview)
  - [Accessibility service](https://developer.android.com/guide/topics/ui/accessibility/service)
  - [Security tips](https://developer.android.com/privacy-and-security/security-tips)
  - [Guide to app architecture](https://developer.android.com/topic/architecture)
- **أبل:**
  - [App and environment](https://developer.apple.com/documentation/uikit/app-and-environment)
  - [Scenes](https://developer.apple.com/documentation/uikit/scenes)
  - [Traits](https://developer.apple.com/documentation/uikit/traits-and-the-trait-environment)
  - [Security](https://developer.apple.com/documentation/security)
  - [Encrypting your app's files](https://developer.apple.com/documentation/uikit/encrypting-your-app-s-files)
  - [Background Tasks](https://developer.apple.com/documentation/backgroundtasks)
  - [User Notifications](https://developer.apple.com/documentation/usernotifications)
  - [Universal Links](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app)
  - [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview)
  - [Accessibility](https://developer.apple.com/documentation/accessibility)
  - [ARC](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
- **غيرهم:**
  - [FCM](https://firebase.google.com/docs/cloud-messaging)
  - [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview)
  - [HTTP Caching (RFC 9111)](https://www.rfc-editor.org/rfc/rfc9111)

## لقيت غلط

قولي. المعلومة الغلط في ريبو زي ده بتتنقل لناس كتير، فتصحيحها بيفرق.

1. **افتح «إيشو» في الريبو**، من التبويبة اللي فوق اسمها «إيشوز».
2. **اكتب فيه:**
   - الشابتر.
   - الجملة الغلط.
   - الصح، ولينك لمصدر من المصادر اللي فوق.
3. **لو الغلط اتأكد:**
   - بيتصلّح في الشابتر.
   - وبيتسجّل في آخر الشابتر تحت «التصحيحات»: إيه اللي اتغيّر، وإمتى، والمصدر.

مفيش تصحيح بيتعمل في السر. أي حد قرا الشابتر قبل كده لازم يقدر يعرف إيه اللي اتغيّر.

</div>
