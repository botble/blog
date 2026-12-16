---
title: "Admin Logo Not Changing in Botble? Four Things to Check"
description: "Uploaded a new admin logo but still see the old one, or nothing at all? Check the right field, the logo color, and the cache."
categories:
  - Tutorials
  - Documentation
tags:
  - botble-cms
  - admin-panel
  - branding
  - cache
image: https://botble.com/storage/news/botble-admin-logo-not-changing-hero.jpg
status: draft
is_featured: false
---

You uploaded your own logo for the admin panel, saved, and the old logo is still there. Or the logo area is now blank. It's almost always one of four small things.

![Four checks when the Botble admin logo does not change](https://botble.com/storage/news/botble-admin-logo-not-changing-hero.jpg)

## 1. Check you used the logo field, not the favicon

The admin settings have separate fields for the logo and the favicon. The favicon is the small icon in the browser tab, so an image uploaded there won't appear in the admin header.

Go to **Settings → Admin appearance** and upload your image in the **Admin logo** field. Save. The page suggests about 150x50 px, and **Logo height (px)** sets how tall the logo shows in the header.

![The Admin logo, Logo height and Admin favicon fields under Settings → Admin appearance](https://botble.com/storage/news/botble-admin-appearance-logo-settings.jpg)

## 2. Check the logo color

If the logo area looks empty, your logo may be there but invisible. A white logo on a white header, or a dark logo on a dark sidebar, simply doesn't show. Try a version with a contrasting color, or a PNG with a transparent background that suits the admin theme you use.

## 3. Clear the CMS cache

Go to **Platform Administration → Cache Management** and click **Clear all CMS cache**.

## 4. Hard refresh your browser

Your browser may still show the old image. Press **Ctrl + Shift + R** on Windows and Linux, or **Cmd + Shift + R** on Mac. If it still looks the same, open the admin in a private or incognito window.

## Still not changing?

If you use Cloudflare or another CDN, purge its cache too. Then upload the logo again with a new file name, so no cache can serve the old one.
