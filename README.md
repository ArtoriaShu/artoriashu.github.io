# artoriashu.github.io

The root of `artoriashu.github.io`. It does two things for the ParcelZip website at <https://artoriashu.github.io/ParcelZip/>, which is built and deployed from [ArtoriaShu/ParcelZip](https://github.com/ArtoriaShu/ParcelZip):

- `robots.txt` points search engines at the site's sitemap. Crawlers read `robots.txt` only at the domain root, and a project site cannot serve it there.
- `index.html` forwards visitors from the bare domain to the ParcelZip site.

Project sites such as `/ParcelZip/` are served from their own repositories and are not affected by this one.
