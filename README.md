# Virtual University Events Directory

PHP and MySQL website for browsing university events with an administrator CRUD control panel.

## Setup

1. Copy the project into your web server folder, such as `htdocs`.
2. Create the database by importing `database.sql` in phpMyAdmin or MySQL.
3. Edit `admin/db.php` if your MySQL username or password is different.
4. Open `index.php` in the browser through Apache.
5. Public login sends admins to the admin panel and saves new user accounts.
6. Admin account: username `admin`, password `admin`.

## Pages

- `index.php`: home page with featured events, quick access, participant names/IDs, recent events, navigation, and footer.
- `events.php`: searchable and filterable event cards.
- `event.php`: full event details, sharing, calendar link, booking modal, and related events.
- `about.php`: purpose, vision, six-member team, and event submission policies.
- `contact.php`: contact form with JavaScript validation and Bootstrap alerts.
- `admin/`: login, dashboard, add, edit, and delete event pages.
