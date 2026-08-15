# 🚀 Hakaton veb-sayt shabloni

Har qanday mavzuga tez moslab bo'ladigan, uzun va to'liq bitta sahifali (single-page) veb-sayt shabloni. Toza HTML, CSS va vanilla JavaScript'da yozilgan — **hech qanday freymvork, npm install yoki build jarayoni kerak emas**. VS Code'da ochib, darhol ishlayverasiz.

## 📁 Fayl tuzilishi

```
hackathon-template/
├── index.html      → sahifaning butun tarkibi (matn, bo'limlar)
├── css/
│   └── style.css   → dizayn: ranglar, shriftlar, joylashuv
├── js/
│   └── script.js   → interaktivlik: menyu, animatsiya, forma
└── README.md        → shu fayl
```

## ▶️ Qanday ishga tushirish

1. `hackathon-template` papkasini VS Code'da oching.
2. `index.html` faylini ustiga sichqoncha bilan bosib **"Open with Live Server"** ni tanlang (agar o'rnatilmagan bo'lsa, Extensions'dan "Live Server" qidirib o'rnating).
   - Yoki oddiygina `index.html` faylini brauzerda ochish ham yetarli.
3. Tayyor — sayt ishlayapti!

## 🎨 Mavzuni tez almashtirish (3 qadam)

**1-qadam — Ranglar.** `css/style.css` faylining eng boshida `:root { ... }` bo'limi bor. Shu yerdagi `--accent` (asosiy rang) va boshqa o'zgaruvchilarni almashtiring — butun sayt yangi rangga o'tadi.

**2-qadam — Matn.** `index.html` faylida har bir bo'lim ustida `🔧 O'ZGARTIRING` deb yozilgan izohlarni topasiz. Shu izohlar ostidagi sarlavha, matn va tugmalarni o'z loyihangizga moslang.

**3-qadam — Bo'limlarni tanlab olish.** Sahifada 13 ta bo'lim bor (Hero, Muammo, Yechim, Xususiyatlar, Qanday ishlaydi, Statistika, Jamoa, Fikrlar, Narxlar, SSS, Bog'lanish va h.k.). Kerak bo'lmagan bo'limni `index.html` ichidan butunlay o'chirib tashlashingiz mumkin — hech narsa buzilmaydi.

## 🧩 Sahifadagi bo'limlar

| Bo'lim | ID | Nima uchun |
|---|---|---|
| Hero | `#home` | Asosiy sarlavha + soxta kod-muharriri animatsiyasi |
| Muammo | `#muammo` | Qanday qiyinchilikni hal qilyapsiz |
| Yechim | `#yechim` | Mahsulotingiz nima qiladi |
| Xususiyatlar | `#xususiyatlar` | 6 ta asosiy imkoniyat (bento grid) |
| Qanday ishlaydi | `#qanday-ishlaydi` | 3 qadamli jarayon |
| Statistika | — | Hisoblanadigan raqamlar |
| Jamoa | `#jamoa` | Jamoa a'zolari |
| Fikrlar | `#fikrlar` | Foydalanuvchi sharhlari (slider) |
| Narxlar | `#narxlar` | Tarif rejalari (kerak bo'lmasa o'chiring) |
| SSS | `#sss` | Ko'p so'raladigan savollar (accordion) |
| Bog'lanish | `#aloqa` | Email formasi + footer |

## ⚙️ Ishlaydigan funksiyalar (JS)

- Yorug' / qorong'i rejim almashtirgich
- Mobil menyu (hamburger)
- Sahifa aylanish progress-chizig'i va "yuqoriga qaytish" tugmasi
- Scroll qilganda paydo bo'ladigan animatsiyalar (har qanday elementga `data-reveal` qo'shsangiz ishlayveradi)
- Hero'dagi kod-muharriri typewriter effekti
- Statistika bo'limidagi raqamlarning avtomatik hisoblanishi
- SSS accordion
- Fikrlar sliderining chapga/o'ngga tugmalari
- Aloqa formasi (hozircha faqat namoyish — pastga qarang)

## 📬 Formani haqiqiy qilish

Hozir "Bog'lanish" formasi haqiqiy serverga ulanmagan — faqat qanday ishlashini ko'rsatadi. Uni real qilish uchun `js/script.js` faylidagi 10-bo'limga o'ting va ikkita variantdan birini tanlang:

1. **O'z backend'ingiz** — `fetch('https://api-manzilingiz.com/...')` orqali.
2. **Tayyor xizmat** — [Formspree](https://formspree.io) yoki shunga o'xshash bepul xizmatga ro'yxatdan o'ting va ular bergan URL'ni qo'ying.

## 💡 Maslahat

Hakaton kechasi vaqtni tejash uchun: avval **rangni** o'zgartiring (1 daqiqa), keyin **Hero** va **Yechim** bo'limlaridagi matnni yozing (bu hakamlar birinchi ko'radigan joy), so'ng qolgan bo'limlarni to'ldiring. Omad! 🍀
