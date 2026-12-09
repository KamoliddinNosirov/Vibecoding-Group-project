# Yo‘lchi — Ichki turizm agentligi (Jamoa 3)

Ushbu loyiha **3 nafar o‘quvchi** tomonidan **3 ta sahifa**dan iborat jamoaviy veb-sayt sifatida yaratilmoqda. Loyihani `git pull` qilib olgan har bir jamoa a’zosi shu hujjat orqali qilingan ishlar, umumiy komponentlar va Figmada qolgan bo‘limlar haqida to‘liq ma’lumot olishi mumkin.

Dizayn tizimi va rang/shrift qoidalari alohida [LOYIHA_QOIDALARI.md](LOYIHA_QOIDALARI.md) faylida jamlangan.

---

## 1. Loyiha fayllari tuzilmasi

```text
Yolchi/
├── LOYIHA_QOIDALARI.md   # Dizayn tizimi (ranglar, shriftlar, oraliqlar, komponent qoidalari)
├── README.md             # Loyiha holati, bajarilgan ishlar va qolgan bo‘limlar ro‘yxati
├── style.css             # Umumiy uslublar (Header, Footer, tugmalar, kartochkalar, Bosh sahifa)
├── index.html            # 1-o‘quvchi: Bosh sahifa (TAYYOR)
└── assets/               # Logo va Bosh sahifa rasmlari
    ├── logo.svg
    ├── registon.jpg
    ├── samarqand.jpg
    ├── buxoro.jpg
    └── xiva.jpg
```

---

## 2. Bajarilgan ishlar (Holat: 1-bosqich yakunlandi)

### 2.1. Umumiy dizayn tizimi (`style.css`)
- Google Fonts orqali **Inter** (`400`, `500`, `600`, `700`) shrifti ulandi.
- `:root` ichida barcha rang o‘zgaruvchilari (`--asosiy`, `--toq`, `--och`, `--matn`, `--kulrang`, `--chegara`) e’lon qilindi.
- Barcha sahifalarda qayta ishlatiladigan klasslar yozildi:
  - **Header:** `.site-header`, `.header-inner`, `.logo`, `.header-nav`, `.nav-links`, `.nav-link` (`.active`), `.header-phone`
  - **Footer:** `.site-footer`, `.footer-inner`, `.footer-columns`, `.footer-brand`, `.footer-col`, `.footer-copy`
  - **Tugmalar:** `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-sm`
  - **Tur kartochkasi:** `.cards-grid`, `.tour-card`, `.tour-card-media`, `.tour-card-body`, `.tour-card-title`, `.tour-card-meta`, `.tour-card-footer`, `.tour-card-price`
  - **Afzallik kartochkasi:** `.feature-card`, `.feature-badge`, `.feature-title`, `.feature-desc`
- Kichik ekranlar (`<= 1260px`, `<= 992px`, `<= 768px`) uchun moslashuvchan (*responsive*) qoidalar qo‘shildi.

### 2.2. 1-o‘quvchi — Bosh sahifa (`index.html`)
Quyidagi bo‘limlar Figma maketi (`1-o‘quvchi · index.html · Bosh sahifa`) asosida to‘liq yaratildi:
- [x] **Header (umumiy qism):** `Yo‘lchi` logosi, `Bosh sahifa`, `Turlar`, `Buyurtma` menyusi va `+998 90 000 00 00` tugmasi.
- [x] **Hero (katta banner):** *«O‘zbekistonni biz bilan kashf eting»* sarlavhasi, izoh, `Turlarni ko‘rish` va `Bepul maslahat` tugmalari hamda Registon maydoni rasmi (`assets/registon.jpg`).
- [x] **Qidiruv paneli:** `Qayerga?`, `Sana`, `Necha kishi` maydonlari va `Qidirish` tugmasi.
- [x] **Mashhur yo‘nalishlar:** 3 ta tur kartochkasi (`Samarqand`, `Buxoro`, `Xiva`) — haqiqiy rasmlar, narxlar va `Batafsil` tugmalari bilan.
- [x] **Nega Yo‘lchi? (Afzalliklar):** 3 ta afzallik kartochkasi (`01 Hammasi bir narxda`, `02 Kichik guruhlar`, `03 24/7 aloqa`).
- [x] **Footer (umumiy qism):** Brend ma’lumoti, `Aloqa` ustuni, `Sahifalar` ustuni va `© 2026 Yo‘lchi · o‘quv loyihasi`.

---

## 3. Jamoa a’zolari uchun yo‘riqnoma (2- va 3-o‘quvchilar)

1. Loyihani yangilab oling:
   ```bash
   git pull
   ```
2. Yangi sahifangizda (`turlar.html` yoki `buyurtma.html`) bir xil `style.css` faylini ulang:
   ```html
   <link rel="stylesheet" href="style.css">
   ```
3. `index.html` faylidan **Header** (`<header class="site-header">...</header>`) va **Footer** (`<footer class="site-footer">...</footer>`) bloklarini aynan ko‘chirib oling.
   - O‘zingizning sahifangizdagi menyu havolasiga `active` klassini bering (masalan, `turlar.html` da `<a href="turlar.html" class="nav-link active">Turlar</a>`).
4. Yangi sahifaga xos qo‘shimcha CSS klasslarni `style.css` ning pastki qismiga qo‘shishingiz mumkin (`:root` dagi rang o‘zgaruvchilaridan foydalanib).
5. `Turlar` sahifasidagi tur kartochkalari uchun `index.html` dagi `.tour-card` tuzilmasini aynan saqlab qoling (qoidaga ko‘ra Bosh sahifa va Turlar sahifasida kartochkalar bir xil bo‘lishi shart).

---

## 4. Figmada qolgan sahifalar va bo‘limlar (Rejada)

### 4.1. 2-o‘quvchi · `turlar.html` · Turlar sahifasi (Kutilmoqda)
Figmadagi `2-o‘quvchi · turlar.html · Turlar` maketi tarkibi:
- [ ] **Header (umumiy qism)** — `Turlar` menyusi faol holatda.
- [ ] **Turlar bo‘limi:**
  - Sarlavha (`H2`) va izoh.
  - **Toifalar filtri (tugma/pill’lar):** `Hammasi`, `1 kunlik`, `2–3 kunlik`, `Tog‘ sayohati`.
  - **6 ta tur kartochkasi (3×2 panjara):**
    1. `Samarqand`
    2. `Buxoro`
    3. `Xiva`
    4. `Chimyon tog‘lari` *(yangi rasm kerak)*
    5. `Zomin` *(yangi rasm kerak)*
    6. `Nurota va Aydarko‘l` *(yangi rasm kerak)*
- [ ] **Footer (umumiy qism)**

### 4.2. 3-o‘quvchi · `buyurtma.html` · Buyurtma sahifasi (Kutilmoqda)
Figmadagi `3-o‘quvchi · buyurtma.html · Buyurtma` maketi tarkibi:
- [ ] **Header (umumiy qism)** — `Buyurtma` menyusi faol holatda.
- [ ] **Forma bo‘limi (2 ustunli joylashuv):**
  - **Chap ustun — Buyurtma formasi:**
    - Sarlavha (`H2`) va izoh (*«Formani to‘ldiring — menejer 30 daqiqa ichida...»*)
    - Kiritish maydonlari: `Ismingiz`, `Telefon`, `Tur`, `Sana`, `Necha kishi`, `Izoh` (textarea) va yuborish tugmasi.
  - **O‘ng ustun — Ma’lumot kartasi (`Buyurtmangiz`):**
    - `Tur` (*Samarqand, 1 kun*)
    - `Sana` (*14-dekabr*)
    - `Kishi` (*2*)
    - `Jami` (*900 000 so‘m*)
- [ ] **Savol-javob bo‘limi:**
  - `To‘lov qanday bo‘ladi?` — *Naqd yoki karta bilan, sayohatdan oldin.*
  - `Bekor qilsam pul qaytadimi?` — *3 kun oldin bekor qilinsa — to‘liq qaytariladi...*
  - `Bolalar uchun chegirma bormi?` — *7 yoshgacha — 50% chegirma.*
- [ ] **Footer (umumiy qism)**
