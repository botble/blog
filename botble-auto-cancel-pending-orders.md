---
title: "Auto-Cancel Unpaid Orders in Botble and Free Up Stock"
description: "Unpaid online orders can hold stock for days. Turn on automatic cancellation of pending orders and make sure the cron job that runs it is set up."
categories:
  - Tutorials
  - Documentation
tags:
  - botble-cms
  - ecommerce
  - orders
  - cronjob
  - laravel
image: https://botble.com/storage/news/botble-auto-cancel-pending-orders-hero.jpg
status: draft
is_featured: false
---

A customer starts paying by card, closes the tab, and the order sits as pending. Meanwhile the items in it are held, so other shoppers see them as out of stock.

Botble can cancel these unpaid orders for you after a set time and put the stock back. It takes one setting and a working cron job.

![Unpaid Botble orders cancelled automatically by a setting and a cron job](https://botble.com/storage/news/botble-auto-cancel-pending-orders-hero.jpg)

## 1. Turn on auto-cancel

This feature arrived in June 2026 (Shofy 1.4.8, for example). Update to the release after it (Shofy 1.4.9) or later, which stops it from cancelling orders whose payment was already captured.

Go to **Ecommerce → Settings → Pending Orders** and:

- Turn on automatic cancellation of pending orders.
- Set how many minutes to wait before an unpaid order is cancelled. Give customers enough time to finish a slow payment.

Save the settings.

## 2. Know which orders it touches

Auto-cancel is for orders waiting on an online payment. It leaves these alone:

- Cash on delivery orders.
- Bank transfer orders, since those can take days to arrive.

When an order is cancelled, its items go back into stock.

## 3. Make sure the cron job runs

The check runs through Laravel's scheduler, so your server has to run Botble's cron job. Most problems with this feature come down to a missing cron job.

Add this line in your hosting panel's Cron Jobs page, set to run every minute:

```bash
* * * * * /usr/local/bin/php /path-to-your-project/artisan schedule:run >> /dev/null 2>&1
```

Change the PHP path and project path to match your server. Your host can tell you the PHP path if you're not sure.

Then go to **Admin → Platform Administration → Cronjob** to check that Botble sees the cron job running. More details: [Cronjob](https://docs.botble.com/cms/cronjob.html).

## 4. Test it

1. Set the wait to a short time for the test.
2. Place an order on your store and choose an online payment method, then close the payment page without paying.
3. After the wait, plus a few minutes, open **Ecommerce → Orders**. The order should show as cancelled and the stock should be back.
4. Set the wait back to your normal value.

## FAQ

### Can a customer still pay after the order is cancelled?

No. They need to place a new order. That's why a generous wait time is safer than a very short one.

### I don't see the Pending Orders settings

Update to a recent version of Botble and the Ecommerce plugin.
