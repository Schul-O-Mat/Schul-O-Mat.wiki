# Installation 
1. Webserver mit MySQL installieren
    * Windows: z.B [XAMPP](https://www.apachefriends.org/)
    * Linux: Apache2 mit MySQL z.B über APT
2. [Composer installieren](https://getcomposer.org/doc/00-intro.md)
3. Datenbank auf MySQL Server erstellen
4. .env.example nach .env kopieren
5. .env bearbeiten
    * `DB_DATABASE` -> Datenbankname
    * `DB_USERNAME` -> MySQL Benutzername
    * `DB_PASSWORD` -> MySQL Passwort
6. `php artisan key:generate` ausführen
7. `composer dump-autoload` ausführen
8. `php artisan migrate --seed` ausführen
9. Optional: In der .env die `MAIL_*` Einstellungen ändern.
10. Den Server mit `php artisan serve` auf Port 8000 starten.
