---
title: "Clean URLs in Botble on Shared Hosting: Redirect /public/ and index.php"
description: "Stop Google from indexing /public/ and /index.php/ copies of your Botble pages. Two .htaccess files, 301 redirects, and how to test them."
categories:
  - Tutorials
  - Documentation
tags:
  - botble-cms
  - htaccess
  - apache
  - seo
  - shared-hosting
image: https://botble.com/storage/news/botble-clean-urls-htaccess-hero.jpg
status: draft
is_featured: false
---

On shared hosting you often can't point the domain at Botble's `public/` folder, so the site runs from the project root. It works, but the same page can then open at several addresses:

- `https://example.com/products`
- `https://example.com/public/products`
- `https://example.com/index.php/products`
- `https://www.example.com/products`

Search engines treat these as duplicate pages. The fix is to send every variant to one address with a permanent (301) redirect. This guide is for Apache and LiteSpeed, which read `.htaccess`. On nginx, set the document root to `public/` instead.

![Clean URLs on shared hosting with 301 redirects for /public/ and /index.php/](https://botble.com/storage/news/botble-clean-urls-htaccess-hero.jpg)

## 1. Back up both .htaccess files

You'll edit two files: `.htaccess` in your site root and `public/.htaccess`. Download a copy of each first, so you can put them back if something breaks.

## 2. Replace the root .htaccess

This version assumes your main address is `https://example.com` without www. Change `example.com` to your domain. If your site uses www, flip rule 1 so it adds www instead.

```apache
RewriteEngine on

# 1. Force non-www
RewriteCond %{HTTP_HOST} ^www\.example\.com$ [NC]
RewriteRule ^(.*)$ https://example.com/$1 [R=301,L]

# 2. Remove /public/ and /public/index.php/
RewriteCond %{THE_REQUEST} \s/+public/(?:index\.php/?)?([^?\s]*) [NC]
RewriteRule ^ https://example.com/%1 [R=301,L,NE]

# 3. Remove /index.php/
RewriteCond %{THE_REQUEST} \s/+index\.php/([^?\s]*) [NC]
RewriteRule ^ https://example.com/%1 [R=301,L,NE]

# 4. Remove a standalone index.php
RewriteCond %{THE_REQUEST} \s/+index\.php[\s?] [NC]
RewriteRule ^(.*)index\.php$ https://example.com/$1 [R=301,L,NE]

# 5. Route everything into public/, except SSL certificate checks
RewriteCond %{REQUEST_URI} !^/public/
RewriteCond %{REQUEST_URI} !^/\.well-known/
RewriteRule ^(.*)$ public/$1 [L]
```

Rules 2 to 4 check `%{THE_REQUEST}`, which is the address the visitor actually typed. That's why the internal rewrite in rule 5 doesn't trigger them again and cause a redirect loop.

Rule 5 leaves `/.well-known/` alone, so your host's automatic SSL renewal can still read its check files from the site root. Trailing slashes are handled by the stock rule in `public/.htaccess`, which checks against the real `public/` folder.

## 3. Add the same rules to public/.htaccess

Apache reads `public/.htaccess` too, so add rules 1 to 4 right after `RewriteEngine On` in that file. Keep everything else in the stock Botble file as it is, including the Authorization and X-XSRF-Token header lines, the trailing-slash rule and the last rule that sends requests to `index.php`.

## 4. Turn off the 404-to-homepage redirect

If missing pages redirect to your homepage, search engines see thousands of "soft 404s". Go to **Settings → General**, turn off **Redirect all Not Found requests to homepage** and save, so a missing page returns a real 404.

## 5. Test the redirects

Run these from your computer. Each of the first three should show a `301` and a `location` pointing to the clean address:

```bash
curl -sI https://example.com/public/products | grep -i -E "^(HTTP|location)"
curl -sI https://example.com/index.php/products | grep -i -E "^(HTTP|location)"
curl -sI https://www.example.com/products | grep -i -E "^(HTTP|location)"

# This one should return 404
curl -sI https://example.com/not-a-real-page | grep -i "^HTTP"
```

Then open the homepage, a product page, the admin login and the checkout in your browser to make sure they still load. If you use Cloudflare or another cache, purge it after the change.

## FAQ

### Will this hurt my current rankings?

No. A 301 tells search engines the page moved for good, so the old variants pass their ranking to the clean address over time.

### I get "too many redirects" after the change

Check that your host or CDN isn't also forcing www or non-www the other way. Two opposite rules bounce visitors back and forth. Put back your backup, then keep only one of them.
