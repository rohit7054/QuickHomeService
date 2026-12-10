# Quick Home Service — Android project

इस project में आपकी `QuickHomeService_PWA_index(3).html` फाइल को Android WebView app में रखा गया है।
Customer, Admin और Worker tabs एक ही app में हैं। Supabase और Razorpay के लिए Internet जरूरी है।

## जरूरी जाँच / सुधार
- App shell `https://appassets.androidplatform.net/assets/index.html` secure local origin से खुलेगा।
- PWA service worker का असली नाम `pwabuilder_sw.js` है; आपकी HTML में भी यही नाम था। पहले इसे गलत mismatch बताया गया था—वह मेरी गलती थी। Android के local secure asset path के अनुसार manifest, icons और service worker के paths `/assets/` किए गए हैं।
- PWA icons `assets/icons/icon-192.png` और `icon-512.png` आपके Quick Home Service logo से बनाए गए हैं।
- Booking Razorpay verification endpoint को आपके पहले से बताए गए deployed नाम `verify-razorpay-paymentr` से मिलाया गया है।
- Razorpay/Supabase secret keys को HTML या Android app में embed नहीं किया गया है। Secret keys केवल Supabase Edge Function secrets में रहें।

## APK बनाने का तरीका (Android Studio वाले कंप्यूटर पर)
1. Android Studio खोलें और इस ZIP को extract करके `QuickHomeService_Android` folder Open करें।
2. Gradle sync पूरा होने दें।
3. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
4. Debug APK `app/build/outputs/apk/debug/` में मिलेगा।

## GitHub से APK बनवाना (कंप्यूटर के बिना भी, यदि GitHub account है)
1. इस ZIP को extract करके इसकी सभी files एक नए GitHub repository में upload करें।
2. GitHub repository में Actions tab खोलें।
3. `Build Quick Home Service APK` workflow चुनकर Run workflow दबाएँ (या main branch पर push होने दें)।
4. Run पूरा होने पर Artifacts में `QuickHomeService-debug-apk` मिलेगा। यह testing APK है, Play Store upload के लिए signed AAB नहीं।

## Play Store
Google Play पर डालने के लिए अलग से signed Android App Bundle (AAB), Play Console developer account, app listing, privacy policy, data safety form और testing requirements पूरे करने होंगे। यह project अभी source project है; इस environment में Android SDK/Gradle उपलब्ध नहीं है, इसलिए final APK/AAB यहाँ compile नहीं किया गया।

## ध्यान दें
- पहले debug APK में Customer/Admin/Worker login, booking, service list, Grocery/Electronics, COD और Razorpay को वास्तविक test accounts से जाँचें।
- Android WebView में Razorpay bank-app/UPI handoff हर device पर अलग व्यवहार कर सकता है; Play Store release से पहले वास्तविक payment testing जरूरी है।
- App ID अभी `com.quickhomeservice.app` है। Play Store पर publish करने से पहले इसे final रखना होगा।
