# Top5 Shorts Office

Top5 Shorts Office is a personal automation tool that prepares short videos and uploads them to the owner's YouTube channel. It uses Google OAuth and the YouTube Data API to authorize uploads.

## Privacy Policy

The app uses the authorized YouTube access to upload videos and associated metadata, such as titles and descriptions. Google receives the uploaded video and metadata.

OAuth tokens are used to authorize the app. The setup can store a token locally and in a GitHub Actions repository secret. GitHub Actions runs the workflow; workflow logs and generated media may be stored on GitHub. The workflow is configured to retain generated video artifacts for seven days.

The account owner can revoke the app's access in Google Account connections and remove the local token, repository secret, and workflow artifacts. Google and GitHub handle data in their own services under their respective privacy policies.

Google: https://policies.google.com/privacy
GitHub: https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement

Contact: the repository owner on GitHub.

## Türkçe özet

Bu kişisel araç kısa videolar hazırlar ve yetkilendirilen YouTube kanalına yükler. OAuth belirteci yerel olarak ve GitHub Actions depo sırrında saklanabilir. İş akışı günlükleri ve üretilen medya GitHub'da tutulabilir; video çıktıları için yedi günlük saklama ayarı vardır. Google, yüklenen videoyu ve ilgili bilgileri alır.

Hesap sahibi Google hesabından uygulamanın erişimini kaldırabilir; yerel belirteci, depo sırrını ve iş akışı çıktılarını silebilir. Google ve GitHub kendi hizmetlerindeki verileri kendi gizlilik politikalarına göre işler.
