# ☕ Mola Sırası — Ekip Mola Takip Uygulaması

Çağrı merkezi ekiplerinin mola sırasını kağıt ve mesaj grupları yerine gerçek zamanlı yöneten web uygulaması.
Kendi çalıştığım ekipteki mola karmaşasını çözmek için geliştirdim; iki farklı firmanın ekipleri her gün aktif olarak kullandı.

> 🔗 Canlı demo: _[link ekle]_ · 📸 Ekran görüntüleri aşağıda

## Özellikler

- **Google ile giriş** (Firebase Authentication)
- **Gerçek zamanlı sıra:** aynı anda molada olabilecek kişi sayısını yönetici belirler, boş yer açılınca sıradaki kişi otomatik olarak molaya geçer
- **Bildirim ve zil sesi:** sıran geldiğinde tarayıcı bildirimi gelir
- **Çoklu çalışma alanı:** her firma kendi sırasını görür; kullanıcılar başka alana geçmek için talep gönderir, yönetici onaylar
- **Yönetici paneli:** sırayı düzenleme, limit ayarlama, transfer taleplerini onaylama
- **Günlük kayıtlar ve kural kontrolü:** günde 3'ten fazla mola veya 1 saat dolmadan tekrar mola isteyenler otomatik raporlanır; kayıtlar her sabah sıfırlanır
- **Rapor indirme:** günlük kayıt ve kişi bazlı ihlal raporu (.txt)
- **Karanlık / aydınlık tema**

## Kullanılan teknolojiler

React 19 · Firebase Realtime Database · Firebase Authentication · Firebase Hosting · CSS

## Ekran görüntüleri

| Ana ekran | Yönetici paneli |
| --- | --- |
| ![Ana ekran](docs/ana-ekran.png) | ![Yönetici paneli](docs/yonetici.png) |

## Kurulum

```bash
git clone https://github.com/uygun-rc/mola-sirasi.git
cd mola-sirasi
npm install
cp .env.example .env.local   # yönetici e-postalarını gir
npm start
```

## Neler öğrendim

- Birden çok kullanıcının aynı anda yazdığı gerçek zamanlı veride sıra tutarlılığını sağlamak
- Rol tabanlı yetki (kullanıcı / yönetici) ve çoklu çalışma alanı tasarımı
- Gerçek kullanıcılardan gelen geri bildirimle ürünü sürüm sürüm geliştirmek


---

## 🇬🇧 English

**Break Queue** is a real-time web app that replaces paper lists and chat groups for managing call-center break queues.
I built it to solve the break chaos in my own team; teams at two companies used it every day.

**Features:** Google sign-in · real-time queue with an admin-set limit (next person moves to break automatically) · browser notification and sound when it's your turn · separate workspaces per company with admin-approved transfer requests · admin panel · daily logs with automatic rule checks (more than 3 breaks a day, or a new break within 1 hour) · downloadable daily and per-person reports · dark/light theme.

**Tech:** React 19 · Firebase Realtime Database · Firebase Authentication · Firebase Hosting

**Run locally:** `npm install` → copy `.env.example` to `.env.local` and add admin emails → `npm start`

---

Geliştiren: **Recep Can Uygun** · [rcuygun.art](https://rcuygun.art)
