# My Laravel Blog

Ein modernes Blogsystem auf Basis von **Laravel 11** mit Benutzer-Authentifizierung, Beitragsverwaltung (CRUD), Bild-Upload und responsivem UI.

## Features
- Registrierung/Anmeldung (Auth)
- Beiträge erstellen, bearbeiten, löschen (CRUD)
- Bild-Upload & Medienanzeige (`storage:link`)
- Öffentliche Listen-/Detailseiten
- Responsives Layout (Bootstrap)
- Einfache Branding/Style-Anpassung (CSS)

## Voraussetzungen
- PHP 8.2+, Composer
- MySQL (z. B. XAMPP) oder SQLite
- Node.js (optional für eigene CSS/JS-Builds)

## Lokale Installation
```bash
cp .env.example .env
# .env anpassen (DB Zugangsdaten)
php artisan key:generate
php artisan migrate
php artisan storage:link
php artisan serve
