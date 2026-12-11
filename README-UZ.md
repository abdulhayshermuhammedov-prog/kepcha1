# Kepcha — Android APK va web deploy

Bu paket mavjud `Kepcha-Supabase-Auth.html` faylini Capacitor Android qobig'iga joylaydi. HTML dizayni qayta yozilmagan.

## APK olish (GitHub Actions)
1. GitHub'da yangi, bo'sh repository yarating: `kepcha-app`.
2. Ushbu ZIP ichidagi BARCHA fayl va papkalarni repository root'iga yuklang (yoki kompyuterdan `git push`).
3. Repository → Actions bo'limiga o'ting.
4. `Build Kepcha Android APK` workflow'ini tanlang va `Run workflow` bosing (yoki `main` ga push bo'lsa avtomatik boshlanadi).
5. Build tugagach, shu run sahifasidagi **Artifacts** ichidan `Kepcha-Android-APK` ni yuklab oling.
6. ZIP ichidagi `app-debug.apk` ni Android telefonga yuboring va o'rnating. Android so'rasa, brauzer/fayl menejeriga “Install unknown apps” ruxsatini bering.

Bu birinchi tezkor build — Android debug kaliti bilan imzolangan, o'rnatiladigan va tarqatiladigan APK. Google Play uchun mo'ljallangan doimiy release imzosi emas. Keyin alohida release keystore bilan imzolash kerak.

## Web versiya (Vercel)
1. Vercel'da **Add New → Project** ni tanlang.
2. Yuqoridagi GitHub repository'ni import qiling.
3. Framework Preset: **Other**; Root Directory: repository root. `vercel.json` `www` papkasini publish qiladi.
4. Deploy bosing. Tayyor URL'ni ochib, login va asosiy ekranni tekshiring.

## Muhim cheklov — hozirgi prototip
- HTML ichida Supabase Auth (`signUp`, `signInWithPassword`, session) ulangan.
- Odatlar, bajarilish tarixi, XP va haftalik bonus hozircha `localStorage` da saqlanadi; ular boshqa telefonga/akkauntga avtomatik sinxronlanmaydi.
- Demak, ushbu APK taqdimot va bitta qurilmadagi demo uchun yaroqli; ko'p foydalanuvchili to'liq cloud-sync hali bajarilmagan.
- Supabase `sb_publishable_...` kaliti client-side uchun mo'ljallangan publishable key. Hech qachon `service_role` yoki secret key'ni HTML/ilovaga joylamang.

## Ilova identifikatori
`uz.kepcha.app` — keyingi APK'lar ham aynan shu ID bilan build qilinsin, aks holda yangilash o'rniga alohida ilova bo'lib o'rnatiladi.
