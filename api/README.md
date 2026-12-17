# API Anahtarları Klasörü

Bu klasör, projeyi indirdikten sonra kendi API anahtarlarınızı güvenle yapıştırmanız için oluşturulmuştur.  
Bu klasöre ekleyeceğiniz gerçek anahtar dosyaları `.gitignore` ile korunur ve GitHub'a **asla gönderilmez**.

## 1. Riot Games API Anahtarı (League of Legends — Zorunlu)
1. [Riot Games Developer Portal](https://developer.riotgames.com/) üzerinden API anahtarınızı alın (`RGAPI-...`).
2. Bu klasörün içine **`riot_api_key.txt`** adında bir dosya oluşturun ve anahtarınızı doğrudan içine yapıştırın:
   ```text
   RGAPI-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
   ```
   *(İsterseniz `api/riot_api_key.example.txt` dosyasını kopyalayıp adını `riot_api_key.txt` yapabilirsiniz.)*

## 2. HenrikDev API Anahtarı (Valorant Tracker — İsteğe Bağlı)
Canlı Valorant Tracker verisi için [HenrikDev API](https://docs.henrikdev.xyz/) anahtarınız varsa bu klasörün içine **`henrikdev_api_key.txt`** dosyası oluşturup anahtarınızı yapıştırabilirsiniz. Anahtar eklenmezse Valorant Tracker yerleşik demo/fallback moduyla çalışır.
