# Yo‘lchi — Ichki turizm agentligi (Jamoa 3)

Ushbu loyiha **3 nafar o‘quvchi** tomonidan **3 ta sahifa**dan iborat jamoaviy veb-sayt sifatida yaratilmoqda. Loyihani `git pull` qilib olgan har bir jamoa a’zosi shu hujjat orqali qilingan ishlar, umumiy komponentlar va Figmada qolgan bo‘limlar haqida to‘liq ma’lumot olishi mumkin.

Dizayn tizimi va rang/shrift qoidalari alohida [LOYIHA_QOIDALARI.md](LOYIHA_QOIDALARI.md) faylida jamlangan.

---

## 1. Loyiha fayllari tuzilmasi

```text
Yolchi/
├── LOYIHA_QOIDALARI.md   # Dizayn tizimi (ranglar, shriftlar, oraliqlar, komponent qoidalari)
├── README.md             # Loyiha holati, bajarilgan ishlar va qolgan bo‘limlar ro‘yxati
├── style.css             # Umumiy uslublar (Header, Footer, Bosh sahifa va Buyurtma sahifasi)
├── index.html            # 1-o‘quvchi: Bosh sahifa (TAYYOR)
├── buyurtma.html         # 3-o‘quvchi: Buyurtma sahifasi (TAYYOR)
└── assets/               # Logo va Bosh sahifa rasmlari
    ├── logo.svg
    ├── registon.jpg
    ├── samarqand.jpg
    ├── buxoro.jpg
    └── xiva.jpg
```

---

## 2. Bajarilgan ishlar (Holat: 1- va 3-sahifalar tayyor)

### 2.1. Umumiy dizayn tizimi (`style.css`)
- Google Fonts orqali **Inter** (`400`, `500`, `600`, `700`) shrifti ulandi.
- `:root` ichida barcha rang o‘zgaruvchilari (`--asosiy`, `--toq`, `--och`, `--matn`, `--kulrang`, `--chegara`) e’lon qilindi.
- Barcha sahifalarda qayta ishlatiladigan klasslar yozildi:
  - **Header:** `.site-header`, `.header-inner`, `.logo`, `.header-nav`, `.nav-links`, `.nav-link` (`.active`), `.header-phone`
  - **Footer:** `.site-footer`, `.footer-inner`, `.footer-columns`, `.footer-brand`, `.footer-col`, `.footer-copy`
  - **Tugmalar:** `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-sm`
  - **Tur kartochkasi:** `.cards-grid`, `.tour-card`, `.tour-card-media`, `.tour-card-body`, `.tour-card-title`, `.tour-card-meta`, `.tour-card-footer`, `.tour-card-price`
  - **Afzallik kartochkasi:** `.feature-card`, `.feature-badge`, `.feature-title`, `.feature-desc`
  - **Buyurtma va Savol-javob:** `.order-section`, `.order-layout`, `.order-form-card`, `.form-group`, `.form-control`, `.order-summary-card`, `.faq-list`, `.faq-item`
- Kichik ekranlar (`<= 1260px`, `<= 992px`, `<= 768px`) uchun moslashuvchan (*responsive*) qoidalar qo‘shildi.

### 2.2. 1-o‘quvchi — Bosh sahifa (`index.html`)
- [x] **Header (umumiy qism):** `Yo‘lchi` logosi, `Bosh sahifa` (faol), `Turlar`, `Buyurtma` menyusi va `+998 90 000 00 00` tugmasi.
- [x] **Hero (katta banner):** *«O‘zbekistonni biz bilan kashf eting»* sarlavhasi, izoh, `Turlarni ko‘rish` va `Bepul maslahat` tugmalari hamda Registon maydoni rasmi (`assets/registon.jpg`).
- [x] **Qidiruv paneli:** `Qayerga?`, `Sana`, `Necha kishi` maydonlari va `Qidirish` tugmasi.
- [x] **Mashhur yo‘nalishlar:** 3 ta tur kartochkasi (`Samarqand`, `Buxoro`, `Xiva`) — haqiqiy rasmlar, narxlar va `Batafsil` tugmalari bilan.
- [x] **Nega Yo‘lchi? (Afzalliklar):** 3 ta afzallik kartochkasi (`01 Hammasi bir narxda`, `02 Kichik guruhlar`, `03 24/7 aloqa`).
- [x] **Footer (umumiy qism):** Brend ma’lumoti, `Aloqa` ustuni, `Sahifalar` ustuni va `© 2026 Yo‘lchi · o‘quv loyihasi`.

### 2.3. 3-o‘quvchi — Buyurtma sahifasi (`buyurtma.html`)
- [x] **Header (umumiy qism):** `Buyurtma` menyusi faol holatda.
- [x] **Forma bo‘limi (2 ustun):**
  - **Chap ustun — Turga buyurtma formasi:** `Ismingiz`, `Telefon`, `Tur` (tanlash ro‘yxati), `Sana`, `Necha kishi`, `Izoh` va `Buyurtma berish` tugmasi (yuborilganda tasdiqlash xabari chiqadi).
  - **O‘ng ustun — Buyurtmangiz ma’lumot kartasi:** `Tur`, `Sana`, `Kishi` va `Jami` narx maydonlari formadagi o‘zgarishlarga qarab jonli yangilanadi (boshlang‘ich holat: *Samarqand, 1 kun*, *14-dekabr*, *2*, *900 000 so‘m*).
- [x] **Ko‘p beriladigan savollar (Savol-javob):**
  - *To‘lov qanday bo‘ladi?* — Naqd yoki karta bilan, sayohatdan oldin.
  - *Bekor qilsam pul qaytadimi?* — 3 kun oldin bekor qilinsa — to‘liq qaytariladi.
  - *Bolalar uchun chegirma bormi?* — 7 yoshgacha — 50% chegirma.
- [x] **Footer (umumiy qism).**

---

## 3. Jamoa a’zolari uchun yo‘riqnoma (2-o‘quvchi)

1. Loyihani yangilab oling:
   ```bash
   git pull
   ```
2. `turlar.html` sahifasida bir xil `style.css` faylini ulang:
   ```html
   <link rel="stylesheet" href="style.css">
   ```
3. `index.html` yoki `buyurtma.html` faylidan **Header** (`<header class="site-header">...</header>`) va **Footer** (`<footer class="site-footer">...</footer>`) bloklarini aynan ko‘chirib oling va `Turlar` havolasiga `active` klassini bering.
4. `Turlar` sahifasidagi tur kartochkalari uchun `index.html` dagi `.tour-card` tuzilmasini aynan saqlab qoling (qoidaga ko‘ra Bosh sahifa va Turlar sahifasida kartochkalar bir xil bo‘lishi shart).

---

## 4. Figmada qolgan yagona bo‘lim / sahifa

Hozir Figmada faqat **2-o‘quvchi** qismi qoldi:

### `2-o‘quvchi · turlar.html · Turlar` (Kutilmoqda)
- [ ] **Header (umumiy qism)** — `Turlar` menyusi faol holatda.
- [ ] **Turlar bo‘limi:**
  - Sarlavha (`H2`) va izoh.
  - **Toifalar filtri (tugma/pill’lar):** `Hammasi`, `1 kunlik`, `2–3 kunlik`, `Tog‘ sayohati`.
  - **6 ta tur kartochkasi (3×2 panjara):**
    1. `Samarqand` (`assets/samarqand.jpg` tayyor)
    2. `Buxoro` (`assets/buxoro.jpg` tayyor)
    3. `Xiva` (`assets/xiva.jpg` tayyor)
    4. `Chimyon tog‘lari` *(yangi rasm qo‘shish kerak)*
    5. `Zomin` *(yangi rasm qo‘shish kerak)*
    6. `Nurota va Aydarko‘l` *(yangi rasm qo‘shish kerak)*
- [ ] **Footer (umumiy qism)**
