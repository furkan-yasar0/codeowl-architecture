# CodeOwl — Architecture & Database Design

> **Note:** This repository contains only the database schema and architectural documentation.
> Source code is closed-source. This repo exists to showcase the system design and technical decisions.

---

## What is CodeOwl?

CodeOwl.io is a **coding-education platform**. This repository documents the architecture of the **community modules I built** — forum, DevHub (project sharing), direct messaging, follow system, RBAC and admin — together with their database schema. The learning core (courses, AI tutor) is not part of this repo. **Live:** [codeowl.io](https://codeowl.io/)

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x (Native) |
| Database | MySQL / MariaDB |
| Auth | Google OAuth 2.0 |
| Security | Hash-based file naming, category-based MIME type check |

## Core Features (modules I built)

- **Forum** — Topic creation, code file uploads, like/dislike, comments
- **DevHub** — ZIP-based open-source project sharing with category filtering
- **Direct Messaging (DM)** — Private chat with read/unread tracking
- **Follow System** — User follow/unfollow with follower counts
- **RBAC** — Admin / Premium / Member roles
- **Admin Panel** — User moderation, ban/unban
- **Google OAuth 2.0** — Single sign-on with automatic account creation

## Database Architecture

11 tables. The only formal FK is `forum.c_id → categories.id`. Other relationships are maintained via `username` string references — a design choice made during early development that I would replace with integer FK relationships in a future version.

| Table | Purpose |
|---|---|
| `users` | User accounts with role, ban status, and Google auth flag |
| `categories` | Programming language categories with MIME type and extension |
| `forum` | Forum topics with uploaded code files |
| `commentsforum` | Comments on forum topics |
| `likes` | Forum topic likes |
| `likescomments` | Comment likes |
| `devhub` | Open-source project entries with ZIP files |
| `likedevhub` | DevHub project likes |
| `messages` | Direct messages with read/unread status |
| `lastmessages` | DM inbox summary |
| `follow` | User follow relationships |

See [`schema.sql`](./schema.sql) for the full table structure.

## Key Technical Decisions

**DM Room Key:** Two usernames sorted alphabetically → joined → base64 encoded. Same room code regardless of who initiates.

**Duplicate Like Prevention:** Separate junction tables per content type prevent duplicate likes without complex locking.

**Cascade Username Update:** Username change propagates across all related tables in a single operation. This is necessary because relationships are stored as username strings rather than integer foreign keys.

**File Security:** Files renamed with a time-seeded hash. MIME type validated per category.

## ER Diagram

```mermaid
erDiagram
  categories ||--o{ forum : "c_id FK"
  users {
    int id PK
    string username
    string email
    string role
    int googleAccount
    int banned
  }
  categories {
    int id PK
    string category
    string type
    string extension
  }
  forum {
    int forum_id PK
    string creater
    string title
    int likes
    int c_id FK
  }
  commentsforum {
    int comment_id PK
    string username
    string text
    int likes
    int forum_id
  }
  likes {
    int id PK
    string username
    int forum_id
  }
  likescomments {
    int id PK
    string username
    int comment_id
  }
  devhub {
    int id PK
    string creater
    string title
    int likes
    int c_id
  }
  likedevhub {
    int id PK
    string username
    int d_id
  }
  messages {
    int id PK
    string code
    string m_from
    string m_to
    int seen
  }
  lastmessages {
    int id PK
    string code
    string m_from
    string m_to
    int seen
  }
  follow {
    int id PK
    string follower
    string getFollowed
  }
```

---

*Community modules designed & built by [Furkan Yaşar](https://linkedin.com/in/furkan-yasar0)*

---

# CodeOwl — Mimari ve Veritabanı Tasarımı

> **Not:** Bu repo yalnızca veritabanı şemasını ve mimari dokümantasyonu içermektedir.
> Kaynak kod kapalı kaynaklıdır.

---

## CodeOwl Nedir?

CodeOwl.io bir **kodlama eğitim platformudur**. Bu repo, platformun **benim geliştirdiğim topluluk modüllerinin** — forum, DevHub (proje paylaşımı), özel mesajlaşma, takip sistemi, RBAC ve admin — mimarisini ve veritabanı şemasını belgeler. Eğitim çekirdeği (kurslar, AI tutor) bu reponun kapsamında değildir. **Canlı:** [codeowl.io](https://codeowl.io/)

## Teknoloji Yığını

| Katman | Teknoloji |
|---|---|
| Backend | PHP 8.x (Native) |
| Veritabanı | MySQL / MariaDB |
| Kimlik Doğrulama | Google OAuth 2.0 |
| Güvenlik | Hash tabanlı dosya isimlendirme, Kategori tabanlı MIME türü kontrol |

## Temel Özellikler (geliştirdiğim modüller)

- **Forum** — Konu açma, kod dosyası yükleme, beğeni/beğenmeme, yorumlar
- **DevHub** — ZIP tabanlı açık kaynak proje paylaşımı
- **Özel Mesajlaşma (DM)** — Okundu/okunmadı takipli birebir mesajlaşma
- **Takip Sistemi** — Kullanıcı takip/takipten çıkma
- **RBAC** — Admin / Premium / Member rolleri
- **Admin Paneli** — Kullanıcı moderasyonu, ban/ban kaldırma
- **Google OAuth 2.0** — Tek tıkla giriş, otomatik hesap oluşturma

## Veritabanı Mimarisi

11 tablo. Tek resmi FK `forum.c_id → categories.id`'dir. Diğer ilişkiler `username` string referansları üzerinden kurulmuştur — ilerleyen versiyonlarda integer FK ilişkilerine geçmeyi planlıyorum.

| Tablo | Amaç |
|---|---|
| `users` | Kullanıcı hesapları, rol, ban durumu, Google auth bayrağı |
| `categories` | Programlama dili kategorileri, MIME tipi ve uzantı |
| `forum` | Forum konuları ve yüklenen kod dosyaları |
| `commentsforum` | Forum yorumları |
| `likes` | Forum konusu beğenileri |
| `likescomments` | Yorum beğenileri |
| `devhub` | ZIP dosyalı açık kaynak proje girişleri |
| `likedevhub` | DevHub proje beğenileri |
| `messages` | Okundu/okunmadı durumlu özel mesajlar |
| `lastmessages` | DM gelen kutusu özeti |
| `follow` | Kullanıcı takip ilişkileri |

## Teknik Kararlar

**DM Oda Anahtarı:** İki kullanıcı adı alfabetik sıralanır → birleştirilir → base64 kodlanır. Kimin başlattığından bağımsız aynı oda kodu üretilir.

**Çift Beğeni Önleme:** Her içerik türü için ayrı junction tabloları çift beğeniyi önler.

**Cascade Kullanıcı Adı Güncelleme:** Kullanıcı adı değişikliği tüm ilişkili tablolara tek seferde yansır. İlişkiler integer FK yerine username string üzerinden kurulduğu için bu fonksiyon gerekli hale gelmiştir.

**Dosya Güvenliği:** Dosyalar zaman damgalı hash ile yeniden adlandırılır. MIME tipi kategoriye göre doğrulanır.

## ER Diyagramı

```mermaid
erDiagram
  categories ||--o{ forum : "c_id FK"
  users {
    int id PK
    string username
    string email
    string role
    int googleAccount
    int banned
  }
  categories {
    int id PK
    string category
    string type
    string extension
  }
  forum {
    int forum_id PK
    string creater
    string title
    int likes
    int c_id FK
  }
  commentsforum {
    int comment_id PK
    string username
    string text
    int likes
    int forum_id
  }
  likes {
    int id PK
    string username
    int forum_id
  }
  likescomments {
    int id PK
    string username
    int comment_id
  }
  devhub {
    int id PK
    string creater
    string title
    int likes
    int c_id
  }
  likedevhub {
    int id PK
    string username
    int d_id
  }
  messages {
    int id PK
    string code
    string m_from
    string m_to
    int seen
  }
  lastmessages {
    int id PK
    string code
    string m_from
    string m_to
    int seen
  }
  follow {
    int id PK
    string follower
    string getFollowed
  }
```

---

*Topluluk modülleri [Furkan Yaşar](https://linkedin.com/in/furkan-yasar0) tarafından tasarlandı ve geliştirildi.*
