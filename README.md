# MegaNews

A PHP news publishing project with public article pages and an administration area. Readers can browse news by category or author, search for stories, and open individual articles. The admin pages provide tools for managing posts, categories, and users.

## Project files

- `index.php`, `single.php`, `category.php`, `author.php`, and `search.php` provide the public pages.
- `admin/` contains the login and content management pages.
- `header.php`, `footer.php`, and `sidebar.php` are shared page components.
- `css/`, `fonts/`, and `images/` contain the frontend resources.

## Run it locally

Use a local server with PHP enabled. Review the PHP includes and database configuration before starting the project. The supplied files do not include a SQL schema or database backup, so the original database structure must be recovered before the application can be tested fully.

## Hosting

The application needs a PHP-capable host and its expected database. GitHub Pages cannot run PHP, so this repository is source hosting only.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
