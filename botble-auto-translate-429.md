---
title: "Auto-Translate Stopped with Error 429? How to Finish Your Translations in Botble"
description: "Error 429 means Google Translate's free service is limiting requests. Download ready-made translations first, then auto-translate only what's left, in small batches."
categories:
  - Tutorials
  - Documentation
tags:
  - botble-cms
  - translation
  - multilingual
  - localization
  - laravel
image: https://botble.com/storage/news/botble-auto-translate-429-hero.jpg
status: draft
is_featured: false
---

You click auto-translate for a new language, it runs for a while, then stops with "429 Too Many Requests". Nothing is wrong with your site.

Auto-translate uses Google Translate's free service, which limits how many requests one server can send in a short time. Once you hit that limit, Google refuses requests for a while. Here's how to finish the job without hitting it again.

![Finishing Botble translations after Google Translate error 429](https://botble.com/storage/news/botble-auto-translate-429-hero.jpg)

## 1. Download ready-made translations first

Many languages already have translations you can download, so you only need to auto-translate what's missing. From your site root, run:

```bash
php artisan cms:translations:download-locale fr
```

Replace `fr` with your language code. You can also add a language under **Settings → Languages**.

## 2. Auto-translate in smaller batches

Translate the theme and the core separately, with a break between them, instead of everything at once:

```bash
# Theme texts
php artisan cms:translation:auto-translate-theme fr

# Core and plugin texts
php artisan cms:translation:auto-translate-core fr
```

Both commands skip texts that are already translated. If one stops with a 429, wait a while and run it again; it continues from where it stopped. Add `--override` (or `-o`) only when you want to translate everything again from scratch.

## 3. If 429 keeps coming back

- Wait longer before trying again. Google lifts the limit after a while, but it doesn't say how long.
- On shared hosting, other sites on the same server may share that limit. Running the commands at a quiet time of day can help.
- Translate the most important texts by hand and leave the rest for later.

## 4. Review and fix the results

Machine translation is a good start, not the final version. Review the important texts, such as checkout, buttons and emails, in:

- **Settings → Theme translations** for theme texts.
- **Settings → Other translations** for core and plugin texts.

See [Translation plugin](https://docs.botble.com/cms/plugin-translation.html) for all commands and options.

## FAQ

### Will running the command again overwrite my manual edits?

Not unless you add `--override`. Without it, only empty texts are translated.
