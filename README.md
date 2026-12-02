# Kkkonrad_FacebookPixel

Meta (Facebook) Pixel **and** Conversions API for Magento 2 with Hyvä. Every
key e-commerce event is sent from the browser and, when an access token is set,
from the server as well, under one `event_id`, so Meta deduplicates the pair and
keeps conversions that ad blockers or iOS privacy would otherwise lose.

## Events

| Event | When | Browser | Server (CAPI) |
|---|---|:-:|:-:|
| `PageView` | every page | ✓ | |
| `ViewContent` | product page (configurables as `product_group`) | ✓ | |
| `ViewCategory` (custom) | category page | ✓ | |
| `Search` | search results | ✓ | |
| `AddToCart` | product added to the cart (also AJAX) | ✓ | ✓ |
| `AddToWishlist` | product added to the wishlist | ✓ | ✓ |
| `InitiateCheckout` | checkout opened with items in the cart | ✓ | ✓ |
| `Purchase` | order success page, with order id and totals | ✓ | ✓ |
| `CompleteRegistration` | customer account created | ✓ | ✓ |

Server events carry hashed customer data (email, name, phone, city, postcode, country,
customer id — SHA-256, normalised per Meta's rules), IP, user agent and the `_fbp` /
`_fbc` cookies, which raises Event Match Quality.

## Features

- Pixel + Conversions API with automatic deduplication (`eventID` = CAPI `event_id`)
- Works with the full page cache: page-level events are rendered into the cached page,
  visitor events reach the browser through a Hyvä customer-data section
- Respects Magento's cookie restriction mode: nothing loads until the visitor accepts cookies
- Test mode: with a *Test event code* set, events show up in Events Manager → Test events
  and are logged in the browser console with the CAPI response
- Tracking never breaks the shop: a CAPI error is logged (2 s timeout), add-to-cart and
  checkout carry on
- Website / store-view scope: a different pixel per store

## Requirements

- Magento 2.4, PHP 8.1+
- Hyvä theme (`Hyva_Theme`)
- A Meta Pixel ID; for server events also a Conversions API access token

## Installation

```bash
git clone https://github.com/kkraszy/magento-2-facebook-pixel.git app/code/Kkkonrad/FacebookPixel
bin/magento module:enable Kkkonrad_FacebookPixel
bin/magento setup:upgrade
bin/magento cache:flush
```

## Configuration

**Stores → Configuration → Kkkonrad → Meta (Facebook) Pixel → Pixel and Conversions API**

| Field | What to enter |
|---|---|
| Enable | Yes |
| Pixel ID | Digits from Meta Events Manager → Data sources → your pixel |
| Conversions API access token | Events Manager → Settings → Conversions API → *Generate access token*. Stored encrypted. Leave empty to send browser events only |
| Test event code | From Events Manager → *Test events* (e.g. `TEST12345`). **Clear it before going live** |

From the command line:

```bash
bin/magento config:set kkkonrad_fbpixel/general/enabled 1
bin/magento config:set kkkonrad_fbpixel/general/pixel_id 1234567890
bin/magento cache:flush
```

## Checking that it works

1. Set a **Test event code** and open Events Manager → *Test events*.
2. Browse the shop: open a product, add it to the cart, go to checkout.
3. In the browser console you will see lines like
   `[Meta Pixel] AddToCart {…} eventID AddToCart.3f9c… · CAPI: HTTP 200 {"events_received":1}`.
4. In Events Manager each server event appears next to its browser twin, marked
   *Deduplicated*.
5. Clear the test event code when you are done.

If cookie restriction mode is on, accept cookies first — until then the console shows
`waiting for cookie consent`.

## How it works

| File | What |
|---|---|
| `view/frontend/templates/pixel.phtml` | Pixel base code, consent gate, browser events, dedupe of already-fired ids |
| `ViewModel/Pixel.php` | Page events (`ViewContent`, `ViewCategory`, `Search`) |
| `Observer/Track.php` | One observer for all server events; the event name picks the payload |
| `Model/Tracker.php` | Sends to the Graph API, queues the event for the browser under the same id |
| `CustomerData/Pixel.php` | `fbpixel` customer-data section that hands queued events to the browser once |

## Tests

```bash
vendor/bin/phpunit app/code/Kkkonrad/FacebookPixel/Test/Unit
```

## Not included

- Product catalog feed for Meta Commerce Manager.
- `AddPaymentInfo` and `Lead` events.
- Queued (asynchronous) CAPI sending — events are sent inline with a 2 s timeout.
