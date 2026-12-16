---
title: "Catalog Mode in Botble: Show Products Without Selling Online"
description: "Turn your Botble store into a product catalog: remove cart and checkout, optionally hide prices, and clean up the customer and vendor dashboards."
categories:
  - Tutorials
  - Documentation
tags:
  - botble-cms
  - ecommerce
  - catalog-mode
  - marketplace
  - laravel
image: https://botble.com/storage/news/botble-catalog-mode-hero.jpg
status: draft
is_featured: false
---

Some stores want to show their products but take orders by phone, email or in person. You can do that in Botble without removing the Ecommerce plugin. Turn off the shopping cart, decide what to do about prices, and tidy up the menus customers still see.

![Catalog mode in Botble: show products with no cart or checkout](https://botble.com/storage/news/botble-catalog-mode-hero.jpg)

## 1. Turn off the shopping cart

Recent releases have a built-in catalog mode that hides all product prices and the cart in one switch. It arrived in December 2026 (Shofy 1.4.14, for example), so update first and look for it in **Ecommerce → Settings**.

On an older version, go to **Ecommerce → Settings → Shopping** and turn off **Enable shopping cart**. The Add to cart and Buy now buttons, the cart and checkout are removed from your storefront.

Then go to **Platform Administration → Cache Management** and click **Clear all CMS cache**.

## 2. Decide about prices

If you'd rather not show prices and catalog mode hasn't already hidden them, turn on **Hide product price** on the Shopping settings page. Many catalog sites keep prices visible and add a contact form or phone number on the product page instead. Both work; it depends on how you sell.

## 3. Check related settings

A few other features still talk about buying. Turn off the ones you don't need:

| Feature | Where | What to do |
|---|---|---|
| Digital products | Ecommerce → Settings → Digital Products | Turn off **Is it enabled to support digital products** if you don't sell downloads |
| Returns | Ecommerce → Settings → Return Settings | Turn off **Enable order returns** |
| Marketplace | Marketplace settings | Hide vendor order and payout features (see step 4) |

## 4. Clean up the customer and vendor dashboards

With no orders, menu items like Orders, Invoices and Withdrawals only confuse people. You can remove them from your theme without touching core files.

Create a file in your theme's `functions` folder. Botble loads every PHP file there automatically:

`platform/themes/<your-theme>/functions/catalog-menus.php`

```php
<?php

use Botble\Base\Facades\DashboardMenu;
use Botble\Ecommerce\Facades\EcommerceHelper;

// Customer dashboard: hide order items, add Wishlist
DashboardMenu::for('customer')->beforeRetrieving(function (): void {
    DashboardMenu::make()->removeItem([
        'cms-customer-orders',
        'cms-customer-invoices',
        'cms-customer-address',
    ]);

    if (EcommerceHelper::isWishlistEnabled()) {
        DashboardMenu::make()->registerItem([
            'id' => 'cms-customer-wishlist',
            'priority' => 45,
            'name' => __('Wishlist'),
            'url' => fn () => route('public.wishlist'),
            'icon' => 'ti ti-heart',
        ]);
    }
});

// Vendor dashboard (Marketplace): hide order and payout items
DashboardMenu::for('vendor')->beforeRetrieving(function (): void {
    DashboardMenu::make()->removeItem([
        'marketplace.vendor.orders',
        'marketplace.vendor.discounts',
        'marketplace.vendor.withdrawals',
        'marketplace.vendor.revenues',
    ]);
});
```

Drop the vendor part if you don't use Marketplace. To find the id of another menu item, open the dashboard, inspect that link in your browser's developer tools, and look for its id.

Put this in a child theme, or keep a copy, so a theme update doesn't remove it. See [Dashboard Menu](https://docs.botble.com/cms/dashboard-menu.html) for more on the API.

## 5. Clear the cache and test

Clear the CMS cache again, because dashboard menus can be cached. Then check:

1. A product page shows no Add to cart or Buy now button.
2. Opening `/cart` or `/checkout` no longer lets anyone place an order.
3. A customer account, and a vendor account if you use Marketplace, shows the menus you expect.
