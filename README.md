# MegaNews

A PHP news-site project with public page templates and an administration interface. The supplied pages cover news listings by category or author, search, individual articles, and admin screens for posts, categories, and users.

## Project files

- `index.php`, `single.php`, `category.php`, `author.php`, and `search.php` provide the public pages.
- `admin/` contains the login and content management pages.
- `header.php`, `footer.php`, and `sidebar.php` are shared page components.
- `css/`, `fonts/`, and `images/` contain the frontend resources.

## Run it locally

Use a local server with PHP enabled. The supplied `admin/config.php` file is empty, and there is no SQL schema or database backup. Restore the database connection and schema before expecting the pages to work with stored content. Review the form handlers before relying on the admin screens as a working content-management system.

## Hosting

The application needs a PHP-capable host and its expected database. GitHub Pages cannot run PHP, so this repository is source hosting only.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
