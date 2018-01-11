# Installation 
1. Webserver mit MySQL installieren
    * Windows: z.B [XAMPP](https://www.apachefriends.org/)
    * Linux: Apache2 mit MySQL z.B über APT
2. [Composer installieren](https://getcomposer.org/doc/00-intro.md)
3. `composer install` auführen
4. Datenbank auf MySQL Server erstellen
5. .env.example nach .env kopieren
6. .env bearbeiten
    * `DB_DATABASE` -> Datenbankname
    * `DB_USERNAME` -> MySQL Benutzername
    * `DB_PASSWORD` -> MySQL Passwort
7. `php artisan key:generate` ausführen
8. `composer dump-autoload` ausführen
9. `php artisan migrate --seed` ausführen
10. Optional: In der .env die `MAIL_*` Einstellungen ändern.
11. Optional: Zum Testen der Scheduling-Features
`* * * * * php /path-to-your-project/artisan schedule:run >> /dev/null 2>&1`
als Cronjob anlegen.
12. Optional: Zum Testen der Queue-Features mit `php artisan queue:listen` einen Worker starten
13. Den Server mit `php artisan serve` auf Port 8000 starten.