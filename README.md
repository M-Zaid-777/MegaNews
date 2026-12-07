# MegaNews

PHP news-publishing CMS with public article pages and an administrative dashboard. The project includes category browsing, author pages, search, and management screens for posts, categories, and users.

## Features

- Browse news by category or author and open individual articles.
- Search published content.
- Manage posts, categories, and users through the administration area.

## Project structure

- `index.php`, `single.php`, `category.php`, `author.php`, `search.php` — public pages.
- `admin/` — authentication, configuration, and content-management screens.
- `header.php`, `footer.php`, `sidebar.php` — shared page components.
- `css/`, `fonts/`, `images/` — frontend resources.

## Technology

PHP.

## Local setup

Use a PHP-capable local server. Review the PHP includes and database configuration before running. No SQL schema or seed dump was supplied, so a working database cannot be recreated from this archive alone. Recover the original schema before testing the full application.

## Deployment

Use a PHP-capable host and the database expected by the application. GitHub Pages cannot execute PHP. Do not deploy the source as a functional static news application.

## Repository contents

Source files and supplied assets are retained. Generated build output and Python caches are excluded. Keep private credentials in local environment configuration.

## License

No project license was supplied. Review ownership and third-party asset licenses before redistribution.
