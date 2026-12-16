---
title: "Product Views Stuck at 0 in Botble: Check Your Queue First"
description: "Trending Products shows 0 views? Usually the views are counted but never written. Here is how to fix the queue and page cache settings behind it."
categories:
  - Tutorials
  - Documentation
tags:
  - botble-cms
  - ecommerce
  - queue
  - full-page-cache
  - laravel
image: https://botble.com/storage/news/botble-product-views-stuck-at-zero-hero.jpg
status: draft
is_featured: false
---

If the Trending Products widget on your dashboard shows 0 views for every product, your store is usually fine. The views are counted, but they never get written down.

We see this question often in support, and it almost always comes down to two settings: the queue connection and full-page caching. Here's how to check both.

![Product views stuck at 0 in Botble: check the queue and the page cache](https://botble.com/storage/news/botble-product-views-stuck-at-zero-hero.jpg)

## How Botble counts a product view

When a visitor opens a product page, Botble adds one view for that visitor's session. The daily log that Trending Products reads is written by a queued job, and the widget shows the last 30 days by default.

So two things have to happen: the product page has to reach Laravel, and the queued job has to run.

## 1. Check your queue connection

Open `.env` in your site root and look for `QUEUE_CONNECTION`. You can also see it in the **Queue Connection** row under **Platform Administration → System Information**.

- `sync`: views are saved right away. The queue isn't the problem, so skip to step 3.
- `database` or `redis`: views wait in the queue until a worker picks them up. If nothing runs `queue:work`, they wait forever.

## 2. Switch to sync, or run a worker

On shared hosting, the simplest fix is to process jobs right away:

```dotenv
QUEUE_CONNECTION=sync
```

Laravel reads `.env` again only when its config cache is cleared, and **Clear all CMS cache** doesn't clear that one. If you have SSH, run:

```bash
php artisan optimize:clear
```

Without SSH, ask your host to run it for you.

If you'd rather keep an asynchronous queue, run a worker and keep it alive with Supervisor:

```ini
[program:botble-queue]
command=php /path-to-your-project/artisan queue:work --sleep=3 --tries=3
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/path-to-your-project/storage/logs/queue.log
stopwaitsecs=3600
```

After you deploy new code, run `php artisan queue:restart` so the worker loads it.

## 3. Let product pages reach Laravel

A full-page cache serves product pages without running Laravel, and a page that isn't rendered isn't counted. That applies to Botble's own Page Cache as well as Cloudflare "Cache Everything" rules and LiteSpeed Cache.

Botble's own Page Cache is the **Page cache (server-side) - Beta** setting under **Settings → Cache**. It's off by default, and in **Test (shadow)** mode it stores pages but never serves them, so neither blocks views. If it's set to **On**, add your product URLs to **Never cache these URLs**, one path per line, without the domain:

```text
products/*
```

![The Page cache settings under Settings → Cache, with the Never cache these URLs box](https://botble.com/storage/news/botble-page-cache-never-cache-urls.jpg)

Use the product URL prefix your site actually uses. For a CDN or LiteSpeed, add a matching bypass rule there. Keeping product pages cached for speed is a fair trade too; just expect lower view counts.

More on caching: [Page Cache](https://docs.botble.com/cms/usage-page-cache.html) and [Performance Optimization](https://docs.botble.com/cms/performance-optimization.html).

## 4. Check that it works

1. Open a product page in a private or incognito window, so it counts as a new session.
2. Reload your dashboard. That product should now show at least 1 view.

If you're comfortable with the command line, this shows whether views are written and whether jobs are piling up:

```bash
php artisan tinker --execute="echo \Botble\Ecommerce\Models\ProductView::query()->count().' rows, latest '.\Botble\Ecommerce\Models\ProductView::query()->max('date').PHP_EOL; echo 'jobs pending: '.(\Schema::hasTable('jobs') ? \DB::table('jobs')->count() : 'n/a');"
```

A row with today's date means views are recorded. A `jobs pending` number that keeps growing means no worker is running.
