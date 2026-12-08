# MegaNews

A PHP news-site prototype with sample article listings, a news article layout, and admin screens for posts, categories, and users.

## Project files

- `index.php`, `single.php`, `category.php`, `author.php`, and `search.php` provide the public pages.
- `admin/` contains the login and content management layouts.
- `header.php`, `footer.php`, and `sidebar.php` are shared page components.
- `css/`, `fonts/`, and `images/` contain the frontend resources.

## Run it locally

To preview the supplied layouts, run `php -S 127.0.0.1:8000` from the repository folder. Open `http://127.0.0.1:8000/index.php` for the public pages or `http://127.0.0.1:8000/admin/index.php` for the admin interface. These direct `.php` URLs work without Apache rewrite rules.

## Pending application work

- Listings display sample content. The category, author, and search pages still need to retrieve results from storage.
- The project has no database configuration, schema, or backup. These are needed to replace the sample content with stored records.
- The admin screens still need server-side sign-in, sign-out, and form handling. The delete endpoints are placeholders. The sample screens do not persist changes.

## Hosting

The preview needs PHP. A working deployment also needs the database and application work listed above. GitHub Pages serves static files, so this repository is source hosting only.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
