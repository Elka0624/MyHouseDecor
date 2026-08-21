# Deploy: backend → Railway, frontend → Vercel

Brauzer API ga **to'g'ridan-to'g'ri murojaat qilmaydi**: so'rovlar Vercel
domenidagi `/api` orqali o'tib, u yerdan Railway'ga uzatiladi
(`client/vercel.json` → `rewrites`).

Buning sababi cookie. To'g'ridan-to'g'ri ulanishda frontend va backend turli
saytlarda bo'lib, sessiya cookie'si brauzer uchun **uchinchi tomon cookie'si**
hisoblanadi — Safari va iOS uni har doim, Brave/Firefox/Chrome esa sozlamaga
qarab bloklaydi. Natijasi chalg'ituvchi bo'ladi: login 200 qaytaradi va
foydalanuvchi kirgandek ko'rinadi, lekin keyingi har bir so'rov 401 beradi.

Proxy orqali cookie o'sha saytning o'ziniki bo'ladi, ya'ni hech qanday brauzer
uni bloklamaydi, `HttpOnly` himoyasi saqlanadi va CORS umuman kerak bo'lmaydi.

> `vercel.json` dagi manzil qo'lda yozilgan — Vercel `rewrites` ichida muhit
> o'zgaruvchilarini qo'llab-quvvatlamaydi. **Railway domenini o'zgartirsangiz,
> o'sha faylni ham yangilang.**

---

## 1. Railway (backend)

### 1.1 Servis yaratish

1. Railway → **New Project** → **Deploy from GitHub repo** → shu repo.
2. Servis → **Settings** → **Source** → **Root Directory** ni `server` qilib
   belgilang.

> **Buni o'tkazib yubormang.** Root Directory bo'sh qolsa, Railway repo
> ildizidagi `package.json` ni topadi va uning `build` skripti frontend'ni
> qurishga urinadi:
>
> ```
> > vite build
> sh: 1: vite: not found
> exit code: 127
> ```
>
> `vite` — `client` ning devDependency'si, `NODE_ENV=production` da esa
> devDependency'lar o'rnatilmaydi. Bundan tashqari backend'ga frontend
> build'i umuman kerak emas — u Vercel'da turadi.

Root Directory to'g'ri bo'lsa, Railway `server/package.json` ni ko'radi (unda
`build` skripti yo'q) va `server/railway.json` dagi `npm run start` bilan ishga
tushadi.

### 1.2 Volume — buni o'tkazib yubormang

Baza SQLite fayl. Railway konteynerining diski **vaqtinchalik**: Volume
ulanmasa, har bir deploy'da barcha sotuvlar, mahsulotlar va harajatlar
yo'qoladi.

1. Servis → **Variables** yonidagi **Volumes** → **New Volume**
2. **Mount path:** `/data`
3. `DB_PATH` o'zgaruvchisini `/data/myhouseshop.db` qiling.

Shu sababli `railway.json` da `numReplicas: 1` turibdi — SQLite faylini bir
nechta nusxa bir vaqtda yoza olmaydi. Bu qiymatni oshirmang.

### 1.3 O'zgaruvchilar (Variables)

`JWT_SECRET` ni avval yarating:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

| O'zgaruvchi | Qiymat |
| --- | --- |
| `NODE_ENV` | `production` |
| `JWT_SECRET` | yuqorida yaratilgan qiymat (kamida 32 belgi) |
| `DB_PATH` | `/data/myhouseshop.db` |
| `TRUST_PROXY` | `true` |
| `COOKIE_SECURE` | `true` |
| `COOKIE_SAMESITE` | `none` |
| `CLIENT_ORIGIN` | `https://<loyiha>.vercel.app,https://*.vercel.app` |
| `ADMIN_USERNAME` | do'kon egasining logini |
| `ADMIN_PASSWORD` | kuchli parol (kamida 8 belgi) |
| `ADMIN_NAME` | `To'liq Ism` |

`PORT` ni qo'lda qo'ymang — Railway o'zi beradi.

`CLIENT_ORIGIN` ni Vercel domeni ma'lum bo'lgach kiritasiz, shuning uchun
odatda avval 2-bosqich bajariladi, keyin bu qiymat qo'shiladi.

> `ADMIN_*` o'zgaruvchilari **faqat foydalanuvchilar jadvali butunlay bo'sh
> bo'lganda** ishlaydi. Qayta deploy mavjud hisobni tiklamaydi va parolni
> almashtirmaydi. Birinchi kirishdan keyin ularni Railway'dan o'chirib
> tashlang va profil sahifasidan parolni yangilang.

### 1.4 Tekshirish

Deploy tugagach Railway bergan manzilni oching:

```
https://<servis>.up.railway.app/api/health
```

`{"ok":true,"name":"MyhouseShop CRM API"}` chiqishi kerak.

---

## 2. Vercel (frontend)

1. Vercel → **Add New Project** → shu repo.
2. **Root Directory:** `client`. Framework `Vite` deb aniqlanadi, qolgan
   sozlamalar `client/vercel.json` dan olinadi.
3. **Environment Variables:**

   ```
   VITE_API_URL = /api
   ```

   Bu o'zgaruvchini butunlay o'chirib tashlasangiz ham bo'ladi — `client.js`
   da standart qiymati aynan `/api`. To'liq manzil (`https://...railway.app/api`)
   **yozmang**: u proxy'ni chetlab o'tadi va cookie muammosi qaytadi.
4. `client/vercel.json` dagi `rewrites` manzili sizning Railway domeningizga
   mos ekanini tekshiring.
5. Deploy.

`VITE_API_URL` build paytida bundle ichiga yoziladi — keyinchalik
o'zgartirsangiz, **qayta deploy qilish kerak**.

---

## 3. Yakuniy bog'lash

Proxy orqali kelgan so'rovlar brauzer uchun bir xil saytdan chiqadi, shuning
uchun cookie'ga endi `SameSite=None` kerak emas. Railway'da:

```
COOKIE_SAMESITE=lax
```

`lax` — CSRF hujumlariga qarshi haqiqiy himoya; `none` esa hech qanday himoya
bermaydi va u faqat to'g'ridan-to'g'ri (proxy'siz) ulanish uchun kerak edi.

`CLIENT_ORIGIN` ni ham qoldiring:

```
CLIENT_ORIGIN=https://my-house-decor.vercel.app,https://*.vercel.app
```

Proxy orqali kelgan so'rovlarda `Origin` sarlavhasi bo'lmaydi va CORS
tekshiruvi ishlamaydi, lekin bu qiymat serverga deploy turini bildiradi
(`app.js` client/dist haqidagi ortiqcha ogohlantirishni shunga qarab
o'chiradi).

Railway o'zgaruvchi o'zgarganda servisni avtomatik qayta ishga tushiradi.

---

## 4. Production'da test ma'lumot yo'qligini tekshirish

Loyihada demo ma'lumotlar `npm run seed` orqali qo'shiladi va u
**`NODE_ENV=production` bo'lganda ishlashdan bosh tortadi**. Deploy jarayonida
bu buyruq umuman chaqirilmaydi.

Deploy'dan keyin tekshirish ro'yxati:

- [ ] Login sahifasida hech qanday demo login/parol ko'rsatilmaydi
      (u faqat `import.meta.env.DEV` da chiqadi va production build'da
      butunlay olib tashlanadi).
- [ ] Login maydonining placeholder'i `Loginingiz` — hisob nomini ishora
      qilmaydi.
- [ ] Mahsulotlar sahifasi bo'sh (`Gilam "Klassik" 2x3` kabi demo yozuvlar
      bo'lmasligi kerak).
- [ ] Sotuvlar va Harajatlar sahifalari bo'sh.
- [ ] `admin / admin123` bilan kirib bo'lmaydi.

Agar demo ma'lumot baribir ko'rinsa, bu bazada eski nusxa qolganini
bildiradi. Railway CLI orqali tozalang:

```bash
railway link
railway run npm run setup -- <login> <parol> "<To'liq ism>" --reset
```

`--reset` barcha sotuv, mahsulot, harajat va foydalanuvchilarni o'chiradi.

---

## 5. Zaxira nusxa

Volume ham buzilishi mumkin, shuning uchun vaqti-vaqti bilan:

```bash
railway run npm run backup
```

---

## Tez-tez uchraydigan xatolar

**Login o'tadi, lekin keyin "Tizimga kirish talab qilinadi" chiqadi.**
**Ayniqsa boshqa qurilmada yoki iPhone'da.** Brauzer sessiya cookie'sini
uchinchi tomon cookie'si deb bloklagan. Demak so'rovlar proxy'ni chetlab
o'tib, to'g'ridan-to'g'ri Railway'ga ketyapti. Vercel'da `VITE_API_URL`
qiymati `/api` ekanini (to'liq railway manzili **emas**) va
`client/vercel.json` da `/api/:path*` rewrite'i borligini tekshiring.
O'zgartirgandan keyin Vercel'ni qayta deploy qilish shart.

**Brauzer konsolida CORS xatosi.**
`CLIENT_ORIGIN` dagi manzil brauzerdagi manzil bilan aynan bir xil
bo'lishi kerak: `https://` bilan, oxirida `/` siz.

**So'rovlar `localhost:4000` ga ketyapti.**
Vercel'da `VITE_API_URL` qo'yilmagan yoki qo'yilgandan keyin qayta deploy
qilinmagan.

**Deploy'dan keyin baza bo'shab qoladi.**
Volume ulanmagan yoki `DB_PATH` Volume mount path'idan tashqarida
(`/data/...` bo'lishi shart).

**Railway build'i `vite: not found` (exit code 127) bilan yiqilmoqda.**
Root Directory `server` emas. 1.1-bo'limga qarang.

**Barcha foydalanuvchilar login urinishida bloklanmoqda.**
`TRUST_PROXY=true` qo'yilmagan — proxy ortida hamma so'rov bitta IP dan
kelgandek ko'rinadi.
