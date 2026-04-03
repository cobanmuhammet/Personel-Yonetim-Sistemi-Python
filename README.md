# 📌 Personel Yönetim Sistemi  
Python, PyQt5 ve Supabase kullanılarak geliştirilmiş modern ve kullanımı kolay bir masaüstü personel yönetim uygulaması.

Bu uygulama sayesinde kullanıcılar:

- 👤 Yeni personel ekleyebilir  
- ✏️ Personel bilgilerini güncelleyebilir  
- ❌ Personel silebilir  
- 📄 Tüm personelleri tablo halinde görüntüleyebilir  

Veriler Supabase üzerinde bulut tabanlı PostgreSQL veritabanında saklanmaktadır.

---

## 🛠 Kullanılan Teknolojiler

| Teknoloji | Açıklama |
|----------|----------|
| **Python 3.x** | Uygulamanın programlama dili |
| **PyQt5** | Masaüstü arayüzü (GUI) |
| **Supabase** | Bulut PostgreSQL veritabanı |
| **supabase-py** | Python – Supabase iletişimi |

---

## 📂 Özellikler

### ✔ Personel Ekleme  
Kullanıcı, isim-soyisim, departman ve maaş bilgilerini girerek yeni personel oluşturabilir.

### ✔ Personel Güncelleme  
Seçilen personelin bilgileri otomatik olarak giriş alanlarına yüklenir ve kullanıcı bunları düzenleyip kaydedebilir.

### ✔ Personel Silme  
Tabloda seçilen personel kolayca silinebilir.

### ✔ Otomatik Yenileme  
Her işlem sonrası tablo otomatik güncellenir.

---

### 🖼 Program Arayüzü
![Program Arayüzü](assets/arayuz.png)

### 🗄 Supabase Veritabanı
![Supabase Tablosu](assets/supabase.png)


## 📦 Kurulum

### 1️⃣ Gerekli Kütüphaneleri Yükleyin

```bash
pip install pyqt5
pip install supabase
pip install supabase-py
