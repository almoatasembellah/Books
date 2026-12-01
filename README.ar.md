[English](README.md) | العربية

<div dir="rtl">

# Books · الكتب

REST API (backend بس) لمكتبة كتب تعليمية. الأدمن بيدير عناوين الأقسام (book headers) والتصنيفات والكتب بصورها وملفات الـ PDF والفيديوهات، وبيعمل serial codes؛ والقراء بيتصفحوا المكتبة وينزّلوا الـ PDF بتاع الكتاب.

## المميزات

- Endpoints عامة: عرض الأقسام والتصنيفات والكتب، والكتب حسب القسم أو التصنيف، وكتاب واحد (`/api/get-book-for-id/{id}`)، وتنزيل الـ PDF بتاع الكتاب (`POST /api/books/download/{id}`).
- دخول الأدمن (`POST /api/admin/login`) بـ tokens من Laravel Sanctum ودور `admin` (spatie/laravel-permission).
- للأدمن بس: إضافة وتعديل ومسح الأقسام والتصنيفات والكتب (العنوان، الوصف، المستوى، صورة الغلاف، صور إضافية، ملفات PDF، فيديوهات)، وعرض المستخدمين.
- الـ Serial codes: تعمل مجموعة أكواد مش متكررة لكتاب (`POST /api/generate-serial`) وتعرض الأكواد اللي اتعملت.

## التقنيات المستخدمة

- **التقنيات:** Laravel 10 · PHP 8.1 · Laravel Sanctum · spatie/laravel-permission · MySQL
- **الـ Pattern:** MVC، API بس (الـ Controllers بترجّع JSON)
- **أهم الجداول:** `users`, `book_headers`, `categories`, `books`, `book_categories`, `book_images`, `book_pdfs`, `book_videos`, `serials`, permission tables

## التشغيل على جهازك

المطلوب: PHP، وComposer، وMySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

اعمل داتابيز MySQL وحط اسمها وبيانات الدخول بتاعتها في مفاتيح `DB_*` في `.env`، وبعدها:

```bash
php artisan migrate
php artisan serve
```

وبعدها افتح http://127.0.0.1:8000.

</div>
