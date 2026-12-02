# Bütçe Takip (Android APK)

## GitHub'a Yükleme ve Otomatik APK Release Alma

1. GitHub'da yeni ve boş bir repo oluştur.
2. Bu klasörün içinde terminali aç ve şu komutları çalıştır:

```bash
git init
git add .
git commit -m "İlk sürüm: 6 kategorili bütçe uygulaması"
git branch -M main
git remote add origin <SENIN_GITHUB_REPO_LINKIN>
git push -u origin main

# Release ve APK derlemesini tetiklemek için:
git tag v1.0.0
git push origin v1.0.0
```

3. GitHub reponun **Actions** sekmesinde derleme tamamlandığında **Releases** altından `app-debug.apk` dosyasını indirip telefonuna kurabilirsin.
