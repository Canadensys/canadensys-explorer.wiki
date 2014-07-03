# Internationalized URLs
The Explorer is using full i18n URLs meaning that, for example, the search page URL is `/en/search` for English and `/fr/rechercher` for French.

## Details
Internally, all requests are converted to `/search?lang=fr` or `/search?lang=en`.
e.g. “/fr/rechercher” -> “/search?lang=fr”

This technique deals with the part of the URL path that contains the language and i18n resource name. The application URL mapping can then ignore the language and translation.

## Exclusions
* Query parameters
* Paths that start with `/assets/` (static resources likes JavaScript, CSS and image files)
* Paths that start with `/ws/` (web service end-point)

## Library
The library used to map the received path to a resource path is [OCPSoft Rewrite](
https://github.com/ocpsoft/rewrite).