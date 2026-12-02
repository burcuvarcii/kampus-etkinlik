# Kampüs API - Backend (Sprint 10)

Express.js ve Mongoose / MongoDB ile geliştirilmiş, JWT kimlik doğrulama ve sahiplik (ownership) kontrolüne sahip Kampüs Etkinlikleri REST API uygulaması.

---

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel ortamda çalıştırmak için aşağıdaki adımları izleyin:

```bash
# 1. Bağımlılıkları yükleyin
npm install

# 2. Örnek veritabanı verilerini yükleyin (Seed)
npm run seed

# 3. Geliştirici sunucusunu çalıştırın
npm run dev

# veya normal başlatma için
npm start
```

Sunucu varsayılan olarak `http://localhost:3000` adresinde çalışır.

---

## ⚙️ Ortam Değişkenleri (.env)

Sunucu ve veritabanı yapılandırmasını `.env` dosyasından okur:

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/kampus
JWT_SECRET=uzun-rastgele-bir-gizli-anahtar-yazin
JWT_EXPIRES_IN=1h
```

- `.env.example` dosyası repoda yer alır ve örnek yapılandırmayı içerir.
- `.env` dosyası gizli tutulur ve `.gitignore` ile korunur (asla repoya commit edilmez).
- `JWT_SECRET` tanımlı değilse sunucu başlatılmaz.

---

## 📋 REST Sözleşmesi

### Kimlik Doğrulama (Auth)

| Method | Endpoint | Amaç | Başarılı | Hata |
| :--- | :--- | :--- | :--- | :--- |
| **POST** | `/auth/register` | Yeni kullanıcı kaydı (`_id, name, email` döner) | 201 | 400, 409 |
| **POST** | `/auth/login` | Giriş (`{ token, user }` döner) | 200 | 400, 401 |
| **GET** | `/auth/me` | Token sahibini getirir (Bearer token gerekli) | 200 | 401 |

### Etkinlikler ve Sistem

| Method | Endpoint | Amaç | Yetki | Başarılı | Hata |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GET** | `/health` | Sunucu durumu | Herkes | 200 | — |
| **GET** | `/events ?search= & ?category=` | Listele, ara ve filtrele | Herkes | 200 | — |
| **GET** | `/events/upcoming` | Yaklaşan etkinlikler (tarihe göre sıralı) | Herkes | 200 | — |
| **GET** | `/events/:id` | Tek etkinlik | Herkes | 200 | 404 |
| **POST** | `/events` | Yeni etkinlik (`owner` token'dan alınır) | Token | 201 | 400, 401 |
| **PATCH** | `/events/:id` | Güncelle (güncel kayıt döner) | Token + Sahip | 200 | 400, 401, 403, 404 |
| **DELETE** | `/events/:id` | Sil (gövde yok) | Token + Sahip | 204 | 401, 403, 404 |

### Notlar
- Tarih alanı tüm API istek ve yanıtlarında `"GG-AA-YYYY"` biçimindedir (ör. `"15-10-2026"`).
- Geçersiz veya bulunamayan `:id` tüm tekil endpoint'lerde `404` döndürür.
- Hiçbir kullanıcı yanıtında `passwordHash` yer almaz.
- `PATCH /events/:id` isteğinde `_id`, `owner`, `createdAt`, `updatedAt`, `__v` alanları değiştirilemez.

### Durum Kodları (Status Codes)
- **200 OK**: İstek başarılı oldu.
- **201 Created**: Yeni kayıt başarıyla oluşturuldu.
- **204 No Content**: Etkinlik başarıyla silindi (yanıt gövdesi yok).
- **400 Bad Request**: Doğrulama, tarih biçimi, boş gövde veya korumalı alan hatası.
- **401 Unauthorized**: Eksik, Bearer öneki olmayan, geçersiz ya da süresi dolmuş token; hatalı giriş bilgileri.
- **403 Forbidden**: Token geçerli ancak kullanıcı etkinliğin sahibi değil.
- **404 Not Found**: Belirtilen ID'ye sahip etkinlik veya route bulunamadı.
- **409 Conflict**: Bu e-posta adresi zaten kayıtlı.
- **500 Internal Server Error**: Beklenmeyen sunucu hatası.

### Hata Yanıt Formatı
Tüm hata yanıtları standart formatta döner:
```json
{
  "error": {
    "message": "Event not found"
  }
}
```
