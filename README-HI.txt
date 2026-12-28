HTML STUDIO PRO - ANDROID APK PROJECT

इस प्रोजेक्ट में:
- Offline HTML editor और live preview
- Full-screen preview
- फोन से HTML फाइल खोलना
- HTML फाइल सेव करना
- Back handling
- कोई विज्ञापन/Ads SDK नहीं

APK बनाने का आसान तरीका (Termux + GitHub Actions):
1. ZIP extract करें।
2. GitHub पर नया खाली repository बनाएँ।
3. Termux में project folder खोलें:
   pkg update
   pkg install git
   cd ~/storage/downloads/HTMLStudioPro
4. GitHub repository URL लगाकर:
   git init
   git add .
   git commit -m "HTML Studio Pro first build"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
5. GitHub repository में Actions tab खोलें।
6. "Build HTML Studio Pro APK" workflow चुनें और Run workflow दबाएँ।
7. Build पूरा होने पर workflow run खोलें और Artifacts में HTML-Studio-Pro-APK डाउनलोड करें।
8. ZIP extract करके app-debug.apk फोन में install करें। पहली बार Android unknown-app install अनुमति माँग सकता है।

जरूरी:
- GitHub पर repository private रखना चाहें तो रख सकते हैं।
- यह debug APK है। इसे अपने फोन पर install/test कर सकते हैं।
- GitHub Actions में build करने के लिए इंटरनेट जरूरी है; इंस्टॉल होने के बाद ऐप की editor/viewer सुविधा offline काम करती है।
- Android Studio या Termux में SDK/Gradle का स्थानीय सेटअप अलग से करना पड़ेगा।
