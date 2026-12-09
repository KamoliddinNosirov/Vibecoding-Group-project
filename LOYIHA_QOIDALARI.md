# Yo‘lchi — Loyiha qoidalari va dizayn tizimi

Ushbu hujjat **Yo‘lchi** (ichki turizm agentligi) veb-saytini yaratishda barcha jamoa a’zolari amal qilishi shart bo‘lgan dizayn tizimi, texnik qoidalar va umumiy komponentlar standartini belgilaydi.

---

## 1. Jamoaviy ish va umumiy qoidalar

- **Jamoa tarkibi va tuzilma:** 3 nafar o‘quvchi, 3 ta sahifa (`Bosh sahifa`, `Turlar`, `Buyurtma`).
- **Umumiy qismlar (Header va Footer):** `Header` va `Footer` barcha sahifalarda bir xil bo‘lishi shart. Ularni **1-o‘quvchi** yozadi, qolgan jamoa a’zolari esa `git pull` orqali yuklab olib o‘z sahifalarida ishlatadi.
- **Kartochkalar bir xilligi:** Tur kartochkasi **Bosh sahifa**da ham, **Turlar** sahifasida ham aynan bir xil ko‘rinish va tuzilishga ega bo‘lishi kerak.
- **Rasmlar:** Maketda `RASM` deb belgilangan joylarga mavzuga mos haqiqiy rasmlar joylashtiriladi.
- **Asosiy maket kengligi:** `1440px` (Desktop).

---

## 2. Ranglar (`style.css` o‘zgaruvchilari)

Barcha ranglar `style.css` faylida `:root` ichida CSS o‘zgaruvchilari sifatida e’lon qilinishi kerak:

| O‘zgaruvchi | HEX kodi | Vazifasi |
| :--- | :--- | :--- |
| `--asosiy` | `#0E7C86` | Asosiy brend rangi (tugmalar, urg‘u elementlari, narx, logo belgisi) |
| `--toq` | `#0B2E33` | To‘q fon rangi (masalan, Footer foni) |
| `--och` | `#EAF6F7` | Och fon rangi (rasm o‘rni, raqamli belgi foni va yumshoq bloklar) |
| `--matn` | `#0B2E33` | Asosiy matn va sarlavhalar rangi |
| `--kulrang` | `#557276` | Ikkilamchi matn, izohlar va navigatsiya havolalari rangi |
| `--chegara` | `#D5E8EA` | Kartochkalar va ajratuvchi chiziqlar chegarasi |

```css
:root {
  --asosiy: #0E7C86;
  --toq: #0B2E33;
  --och: #EAF6F7;
  --matn: #0B2E33;
  --kulrang: #557276;
  --chegara: #D5E8EA;
}
```

---

## 3. Tipografika (Shrift)

- **Shrift oilasi:** `Inter` (Google Fonts orqali ulanadi).

| Element | O‘lchami | Qalinligi (Weight) |
| :--- | :--- | :--- |
| **H1 (Asosiy sarlavha)** | `54px` | Bold (`700`) |
| **H2 (Bo‘lim sarlavhasi)** | `36px` | Bold (`700`) |
| **Kartochka nomi** | `20px` | Semi Bold (`600`) |
| **Oddiy matn** | `18px` | Regular (`400`) |

---

## 4. Burchaklar va oraliqlar

- **Burchaklar (`border-radius`):** `12px – 24px` oralig‘ida ishlatiladi (tugma va kichik elementlar uchun kichikroq, kartochkalar uchun kattaroq radius).
- **Oraliqlar (margin, padding, gap):** Faqat quyidagi tizimli o‘lchamlardan foydalaniladi:
  - `8px`
  - `16px`
  - `24px`
  - `32px`

---

## 5. Tugmalar (Buttons)

Loyihada ikki xil tugma uslubi qo‘llaniladi:

1. **Asosiy tugma (`Asosiy tugma`)**
   - Foni: `--asosiy` (`#0E7C86`)
   - Matn rangi: oq (`#FFFFFF`)
   - Chegara: yo‘q
   - Burchaklari yumaloqlangan (`12px` atrofida)

2. **Ikkinchi darajali tugma (`Ikkinchi darajali`)**
   - Foni: shaffof yoki oq
   - Chegara: `1px`–`2px solid` (`--asosiy` `#0E7C86` / `--chegara`)
   - Matn rangi: `--asosiy` (`#0E7C86`) yoki `--matn` (`#0B2E33`)
   - Burchaklari yumaloqlangan (`12px` atrofida)

---

## 6. Umumiy komponentlar

### 6.1. Header (Yuqori qism)
- **Fon:** Oq.
- **Chap tomon (Logo):** `--asosiy` (`#0E7C86`) rangdagi doira belgisi va `Yo‘lchi` yozuvi.
- **O‘ng tomon (Navigatsiya va aloqa):**
  - Sahifa havolalari: `Bosh sahifa`, `Turlar`, `Buyurtma`
  - Aloqa tugmasi (Asosiy tugma uslubida): `+998 90 000 00 00`

### 6.2. Footer (Pastki qism)
- **Fon:** `--toq` (`#0B2E33`), matnlar oq va och kulrang tusda.
- **3 ta ustun:**
  1. **Brend:**
     - `Yo‘lchi`
     - `Ichki turizm agentligi · Farg‘ona`
  2. **Aloqa:**
     - `Farg‘ona sh., Navoiy ko‘chasi, 20`
     - `+998 90 000 00 00`
     - `Dush-Shan 09:00–19:00`
  3. **Sahifalar:**
     - `Bosh sahifa`
     - `Turlar`
     - `Buyurtma`
- **Pastki qator (Copyright):**
  - `© 2026 Yo‘lchi · o‘quv loyihasi`

### 6.3. Kartochkalar

1. **Tur kartochkasi** *(Bosh sahifa va Turlar sahifasida bir xil)*
   - **Yuqori qism:** Rasm joyi (maketda `--och` `#EAF6F7` fonda `RASM` deb ko‘rsatilgan — bu yerga tur rasmi qo‘yiladi).
   - **Asosiy qism:**
     - `Nomi` (`20px`, Semi Bold)
     - `Izoh` (qisqacha tavsif, `--kulrang` rangda)
   - **Pastki qator:**
     - Chapda: `Narx` (`--asosiy` rangda, ajratib ko‘rsatilgan)
     - O‘ngda: `Tugma` (Ikkinchi darajali tugma uslubida)

2. **Raqamli / Afzallik kartochkasi**
   - Oq fonda, yumaloqlangan burchaklar (`12–24px`).
   - **Yuqori chap burchak:** Raqamli belgi (masalan, `01` — `--och` `#EAF6F7` fonda, `--asosiy` matn bilan).
   - `Nomi` (`20px`, Semi Bold).
   - `Izoh` (tavsif matni, `--kulrang` rangda).
