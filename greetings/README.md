# Greetings 🎆

صفحات تهنئة شخصية منشورة على GitHub Pages، كل شخص ليه فولدر ورابط خاص بيه.
Personal greeting pages published on GitHub Pages — one folder and link per person.

## الروابط / Links

- الصفحة الرئيسية: https://moh970ed.github.io/greetings/
- منار: https://moh970ed.github.io/greetings/manar/
- مريم: https://moh970ed.github.io/greetings/mariam/
- شريف: https://moh970ed.github.io/greetings/sherif/
- مروة: https://moh970ed.github.io/greetings/marwa/

## إضافة شخص جديد / Add a new person

1. انسخ `greetings/template/index.html` وحطه في `public/greetings/<name>/index.html`
   (الاسم بالإنجليزي بحروف صغيرة، مثال: `public/greetings/ahmed/index.html`).
2. استبدل كل `{{NAME}}` باسم الشخص، وعدّل كلام التهنئة لو حابب.
3. ضيف كارت جديد للشخص في `public/greetings/index.html`.
4. اعمل commit وpush على `main` — GitHub Pages هيتنشر تلقائيًا.
5. الرابط الجديد هيبقى: `https://moh970ed.github.io/greetings/<name>/`

كل صفحة ملف HTML واحد شامل CSS وJavaScript، من غير أي مكتبات خارجية.

Created by **Mohammed Elsayed**
