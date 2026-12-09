# Yo‘lchi — Ichki turizm agentligi (Jamoa 3)

Ushbu loyiha **3 nafar o‘quvchi** tomonidan **3 ta sahifa**dan iborat jamoaviy veb-sayt sifatida tayyorlanmoqda. Loyihani `git pull` qilib olgan har bir jamoa a’zosi shu hujjat orqali qaysi sahifalar tayyorligi va Figmada qaysi bo‘lim qolganligini ko‘rishi mumkin.

Dizayn tizimi va umumiy qoidalar [LOYIHA_QOIDALARI.md](LOYIHA_QOIDALARI.md) faylida keltirilgan.

---

## 1. Loyiha fayllari tuzilmasi

```text
Yolchi/
├── LOYIHA_QOIDALARI.md   # Dizayn tizimi (ranglar, shriftlar, oraliqlar, komponent qoidalari)
├── README.md             # Loyiha holati va jamoaviy vazifalar taqsimoti
├── style.css             # Umumiy uslublar (Header, Footer, Turlar va Buyurtma sahifalari)
├── index.html            # 1-o‘quvchi: Bosh sahifa (kutilmoqda)
├── turlar.html           # 2-o‘quvchi: Turlar sahifasi (TAYYOR)
├── buyurtma.html         # 3-o‘quvchi: Buyurtma sahifasi (TAYYOR)
└── assets/               # Logo va turlar uchun rasmlar
    ├── logo.svg
    ├── samarqand.jpg
    ├── buxoro.jpg
    ├── xiva.jpg
    ├── chimyon.jpg
    ├── zomin.jpg
    └── aydarkol.jpg      # Hozircha qo‘shilmagan (kvota cheklovi sababli)
```

---

## 2. Bajarilgan ishlar

### 2.1. Umumiy dizayn tizimi (`style.css` va `assets/`)
- `:root` rang o‘zgaruvchilari, `Inter` shrifti, umumiy `Header`, `Footer`, tugmalar va kartochkalar uslublari yozildi.
- `turlar.html` (toifa filtrlari, 6 ta tur kartochkasi) va `buyurtma.html` (buyurtma formasi, ma’lumot kartasi, savol-javoblar) uchun barcha uslublar qo‘shildi.
- `assets/` papkasiga logo va 5 ta yo‘nalish rasmi (`samarqand.jpg`, `buxoro.jpg`, `xiva.jpg`, `chimyon.jpg`, `zomin.jpg`) joylashtirildi (`aydarkol.jpg` keyinroq qo‘shilishi kerak).

### 2.2. 2-o‘quvchi · `turlar.html` · Turlar sahifasi (TAYYOR)
- [x] Umumiy `Header` va `Footer`.
- [x] Toifalar bo‘yicha filtr tugmalari (`Hammasi`, `1 kunlik`, `2–3 kunlik`, `Tog‘ sayohati`).
- [x] 6 ta tur kartochkasi (`Samarqand`, `Buxoro`, `Xiva`, `Chimyon tog‘lari`, `Zomin`, `Nurota va Aydarko‘l`).

### 2.3. 3-o‘quvchi · `buyurtma.html` · Buyurtma sahifasi (TAYYOR)
- [x] Umumiy `Header` (`Buyurtma` faol) va `Footer`.
- [x] `Turga buyurtma` formasi (`Ismingiz`, `Telefon`, `Tur`, `Sana`, `Necha kishi`, `Izoh`, `Buyurtma berish`).
- [x] `Buyurtmangiz` jonli hisob-kitob kartasi (`Tur`, `Sana`, `Kishi`, `Jami`).
- [x] `Ko‘p beriladigan savollar` bo‘limi (3 ta savol-javob).

---

## 3. Figmada qolgan bo‘lim (1-o‘quvchi uchun)

### `1-o‘quvchi · index.html · Bosh sahifa` (Kutilmoqda)
- [ ] **Header (umumiy qism):** `turlar.html` yoki `buyurtma.html` dan ko‘chirib olinadi (`Bosh sahifa` havolasiga `active` qo‘shiladi).
- [ ] **Hero (katta banner):** *«O‘zbekistonni biz bilan kashf eting»*, izoh, `Turlarni ko‘rish` va `Bepul maslahat` tugmalari, `Registon maydoni` rasmi.
- [ ] **Qidiruv paneli:** `Qayerga?`, `Sana`, `Necha kishi` maydonlari va `Qidirish` tugmasi.
- [ ] **Mashhur yo‘nalishlar:** 3 ta tur kartochkasi (`Samarqand`, `Buxoro`, `Xiva` — `.tour-card` klassi bilan).
- [ ] **Nega Yo‘lchi? (Afzalliklar):** 3 ta afzallik kartochkasi (`01 Hammasi bir narxda`, `02 Kichik guruhlar`, `03 24/7 aloqa`).
- [ ] **Footer (umumiy qism):** `turlar.html` yoki `buyurtma.html` dan ko‘chirib olinadi.
