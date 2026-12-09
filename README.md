# Yo‘lchi — Ichki turizm agentligi (Jamoa 3)

Ushbu loyiha **3 nafar o‘quvchi** tomonidan **3 ta sahifa**dan iborat jamoaviy veb-sayt sifatida tayyorlanmoqda. Hozirda barcha sahifalarning boshlang‘ich fayllari yaratilgan bo‘lib, ichida faqat markazlashtirilgan sarlavha (*«Hozircha hechnarsa mavjud emas»*) joylashtirilgan.

Dizayn tizimi va umumiy qoidalar [LOYIHA_QOIDALARI.md](LOYIHA_QOIDALARI.md) faylida keltirilgan.

---

## 1. Loyiha fayllari tuzilmasi

```text
Yolchi/
├── LOYIHA_QOIDALARI.md   # Dizayn tizimi (ranglar, shriftlar, oraliqlar, komponent qoidalari)
├── README.md             # Loyiha tuzilmasi va jamoaviy vazifalar taqsimoti
├── style.css             # Umumiy uslublar fayli (hozircha bo‘shlang‘ich holatda)
├── index.html            # 1-o‘quvchi: Bosh sahifa (boshlang‘ich holat)
├── turlar.html           # 2-o‘quvchi: Turlar sahifasi (boshlang‘ich holat)
└── buyurtma.html         # 3-o‘quvchi: Buyurtma sahifasi (boshlang‘ich holat)
```

---

## 2. Figmada bajarilishi kerak bo‘lgan bo‘limlar (Vazifalar taqsimoti)

### 2.1. 1-o‘quvchi · `index.html` · Bosh sahifa
- [ ] **Header (umumiy qism):** Logo (`Yo‘lchi`), menyu (`Bosh sahifa`, `Turlar`, `Buyurtma`), aloqa tugmasi (`+998 90 000 00 00`). *(1-o‘quvchi yozadi, qolganlar `git pull` bilan oladi.)*
- [ ] **Hero (katta banner):** *«O‘zbekistonni biz bilan kashf eting»*, izoh, `Turlarni ko‘rish` va `Bepul maslahat` tugmalari, `Registon maydoni` rasmi.
- [ ] **Qidiruv paneli:** `Qayerga?`, `Sana`, `Necha kishi` maydonlari va `Qidirish` tugmasi.
- [ ] **Mashhur yo‘nalishlar:** 3 ta tur kartochkasi (`Samarqand`, `Buxoro`, `Xiva`).
- [ ] **Nega Yo‘lchi? (Afzalliklar):** 3 ta afzallik kartochkasi (`01 Hammasi bir narxda`, `02 Kichik guruhlar`, `03 24/7 aloqa`).
- [ ] **Footer (umumiy qism):** `Yo‘lchi`, `Aloqa`, `Sahifalar` ustunlari va mualliflik huquqi.

### 2.2. 2-o‘quvchi · `turlar.html` · Turlar sahifasi
- [ ] **Header (umumiy qism)** — `Turlar` havolasi faol holatda.
- [ ] **Turlar bo‘limi:**
  - Sarlavha (`H2`) va izoh.
  - **Toifalar filtri:** `Hammasi`, `1 kunlik`, `2–3 kunlik`, `Tog‘ sayohati`.
  - **6 ta tur kartochkasi:** `Samarqand`, `Buxoro`, `Xiva`, `Chimyon tog‘lari`, `Zomin`, `Nurota va Aydarko‘l`.
- [ ] **Footer (umumiy qism)**

### 2.3. 3-o‘quvchi · `buyurtma.html` · Buyurtma sahifasi
- [ ] **Header (umumiy qism)** — `Buyurtma` havolasi faol holatda.
- [ ] **Forma bo‘limi:**
  - **Turga buyurtma formasi:** `Ismingiz`, `Telefon`, `Tur`, `Sana`, `Necha kishi`, `Izoh` va `Buyurtma berish` tugmasi.
  - **Buyurtmangiz ma’lumot kartasi:** `Tur`, `Sana`, `Kishi`, `Jami`.
- [ ] **Ko‘p beriladigan savollar (Savol-javob):** 3 ta savol-javob bloki.
- [ ] **Footer (umumiy qism)**
