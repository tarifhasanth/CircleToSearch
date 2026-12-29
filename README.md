# CircleToSearch

Android-এ Circle to Search চালু করার app। Screen-এর যেকোনো জায়গায় circle আঁকলেই সেই অংশ search করা যায়।

## App download

সর্বশেষ build করা APK পাবেন Actions tab-এ:
1. উপরের **Actions** tab-এ যান
2. সর্বশেষ সবুজ tick দেওয়া **Build APK** run-এ click করুন
3. নিচে **Artifacts** থেকে **CircleSearch-APK** download করুন
4. Zip খুলে ভেতরের APK install করুন

## Setup (কীভাবে চালু করবেন)

1. APK install করুন (install-এর সময় "unknown app" allow চাইলে Allow দিন)
2. App খুলুন
3. **Accessibility service** চালু করুন — app-এর button থেকে Settings-এ গিয়ে CircleToSearch service ON করুন
4. Home screen-এ ফিরে আসুন
5. এখন যেকোনো screen-এ নির্দিষ্ট gesture/trigger দিলেই Circle to Search চালু হবে, আঙুল দিয়ে circle এঁকে search করুন

## নিজে build করতে চাইলে

1. এই repository clone করুন
2. Android Studio-তে project খুলুন, অথবা terminal-এ `./gradlew assembleDebug` চালান
3. তৈরি APK পাবেন `app/build/outputs/apk/debug/` folder-এ

GitHub-এ push করলেই Actions নিজে থেকে APK build করে artifact হিসেবে দিয়ে দেয়।

## দরকারি তথ্য

- Android 10 (API 29) বা তার উপরের version লাগবে
- Accessibility permission ছাড়া gesture কাজ করবে না
