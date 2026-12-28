HTML STUDIO PRO V2

Android WebView आधारित HTML Editor + Live Viewer.
सुविधाएँ: Offline editor/viewer, full-screen preview, Android document picker से HTML खोलना,
HTML सेव करना, copy, clear, run और back support। इसमें Ads SDK या विज्ञापन नहीं हैं।

APK build:
GitHub repository में इस प्रोजेक्ट की सभी फाइलें push करें। Actions में
'Build HTML Studio Pro V2 APK' workflow चलेगा। सफल run के Artifacts से
HTML-Studio-Pro-V2-APK डाउनलोड करें और ZIP खोलकर app-debug.apk इंस्टॉल करें।

Termux से नई repository में:
pkg install git unzip -y
cd ~/storage/downloads/HTMLStudioPro-V2/HTMLStudioPro
git init
git add .
git commit -m "HTML Studio Pro V2"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main

पुरानी repository में डालना हो तो V2 की सभी फाइलें पुराने project folder में copy/replace करें,
फिर git add ., git commit और git push चलाएँ। .github/workflows/build.yml भी replace करें।
