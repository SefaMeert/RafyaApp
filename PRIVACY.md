# Rafya Gizlilik Politikası

Son güncelleme: 11.12.2026

Rafya, verilerini mümkün olduğunca cihazında tutacak şekilde tasarlanmıştır.

## Toplanan veriler

Rafya geliştiricisi tarafından sunulan bir hesap sistemi, reklam ağı veya analiz servisi yoktur. Kitapların, notların, alıntıların, okuma oturumların ve raf ayarların cihazında yerel olarak saklanır.

## İsteğe bağlı servisler

- **Kitap arama:** Kitap bilgileri Google Books ve Open Library üzerinden sorgulanabilir; bu istekler ilgili servislere iletilir.
- **Yapay zekâ (Gemini):** Yalnızca kendi API anahtarını eklediğinde kullanılır. Görsel ve metinler doğrudan Google'ın Gemini servisine gönderilir. Kullanım kotası kendi Google hesabına aittir.
- **Google Drive yedekleme:** Yalnızca sen bağladığında ve yedekleme başlattığında kullanılır.
- **Kamera / galeri:** Yalnızca görsel eklerken kullanılır.
- **Güncelleme kontrolü:** Uygulama, yeni sürüm olup olmadığını kontrol etmek için `rafyaupdates.sefameert.net` adresine istek gönderir. Bu istek kişisel veri göndermez; sunucu normal bir web isteğinde olduğu gibi IP adresini görebilir.

API anahtarları Android Keystore ile şifrelenerek cihazda saklanır ve Rafya yedeklerine dahil edilmez.

## Verilerin silinmesi

Uygulama verilerini Android ayarlarından temizleyerek veya uygulamayı kaldırarak yerel verilerini silebilirsin. Google Drive yedeklerini Drive hesabından, Gemini verilerini Google hesabın üzerinden yönetebilirsin.

## İletişim

- Destek: rafyadestek@gmail.com
- Web: https://rafya.sefameert.net
