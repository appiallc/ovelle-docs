---
layout: default
title: Ovelle theme documentation
---

# Ovelle theme documentation

> **Ovelle** is a Shopify theme for fine jewelry stores, by James.

## Getting started

### Install the theme
1. In your Shopify admin, go to **Online Store > Themes**.
2. Add **Ovelle** to your theme library, then select **Customize** to open the theme editor.
3. When you're happy with how it looks, select **Publish**.

### First steps
1. **Logo and favicon:** **Theme settings > Brand**. Logos of any shape work. The favicon should be a 32 x 32px .png.
2. **Colors and fonts:** **Theme settings > Colors** and **Typography**.
3. **Navigation:** create a **Main menu** and a **Footer** menu in **Content > Menus**. Three levels (for example *Rings > Engagement > Oval*) turn the header dropdown into a mega menu.
4. **Home page:** add, remove and reorder sections in the theme editor. Every section is described below.

## Theme settings

| Group | What you can change |
|---|---|
| Brand | Logo, logo width, favicon, phone number, contact email, WhatsApp number (shows a floating chat button) |
| Colors | Background, soft background, text, muted text, accent, borders, dark sections, sale badge, and a matching text color for each colored background |
| Typography | Heading font and body font (any font from the Shopify font library), heading size, body text size |
| Layout | Page width, corner radius, reveal sections on scroll |
| Products | Second image on hover, metal swatches on product cards, product tags used for the "Lab grown" and "Natural" badges |
| Cart | Cart type (drawer or page), free shipping threshold for the progress bar, gift note field |
| Social media | Links for Instagram, Facebook, Pinterest, YouTube, TikTok, X (Twitter), Snapchat, Tumblr and Vimeo. Icons appear in the footer for every link you add. |

**Accessibility tip:** the accent color is used for small text such as eyebrows. Keep it dark enough to read on your background (the default has a 5:1 contrast ratio).

## Sections

### Header and footer
- **Announcement bar:** rotating messages, with an optional link on the right.
- **Header:** main menu, mega menu with diamond shape icons, promotional image tiles inside the mega menu, the customer account menu, and country/language selectors in the mobile menu.
- **Footer:** menus, contact details, newsletter signup, social media icons, payment icons, country/region and language selectors, the **Follow on Shop** button, and an optional "Powered by Shopify" link.

### Home page and landing pages
| Section | Use it for |
|---|---|
| Hero slideshow | Full-width image slides with heading, text and up to two buttons. Separate mobile images are supported. |
| Trust badges | Short store promises with icons (shipping, returns, certification). |
| Category grid | Collection tiles. Uses the collection image unless you choose a different one. |
| Scrolling text | A moving strip of short highlights. |
| Shop by style / Shop by shape | Visual shortcuts to ring styles or diamond shapes. They link to a search unless you set a link. |
| Image with text | An image next to a heading, text, checklist and button. |
| Featured collection | A product grid, with optional tabs for several collections. |
| Featured product | One product with media gallery, variant picker, price, Shop Pay Installments and buy buttons. Supports app blocks. |
| Testimonials | Customer quotes with optional star rating and photo. |
| Diamond 4Cs guide | Explains cut, color, clarity and carat. |
| Lab vs natural | A comparison table with two columns. |
| Call to action banner | A background image with a message, features and a button. |
| FAQ | Questions and answers in expandable rows. |
| Image gallery | 1–12 images with optional captions and links. Columns follow the number of images, and leftover images are centered. Swipes on mobile. |
| Newsletter | Email signup. Signups appear in **Customers** with email marketing consent. |
| Rich text | A heading and formatted text. |
| Ring size guide | Measuring steps and a size chart. |
| Custom Liquid | Your own Liquid, HTML or app snippets. |

### Product page
Every element of the product information area is a block that you can reorder or remove: badges, title, price, variant picker, engraving field, buy buttons, delivery estimate, diamond specifications, trust icons, collapsible tabs, expert help, text, complementary products, Custom Liquid and app blocks.

- **Variant picker:** shows color or image swatches automatically when you set swatches on the product's option values. Metal options get matching color dots.
- **Price:** shows compare-at price, savings percentage, unit price, and the Shop Pay Installments message.
- **Buy buttons:** quantity selector, accelerated checkout buttons, pickup availability, and a recipient form for gift cards.
- **Complementary products:** set them with the Search & Discovery app.
- **Diamond specifications:** filled from product metafields (see below).

### Collection and search pages
Filtering and sorting use the Shopify Search & Discovery app. Add filters such as availability, price, metal, shape and carat in **Search & Discovery > Filters**. Shape filters show diamond icons.

### Cart
Choose a cart drawer or a cart page. The cart shows variant options, line item properties, subscription plans, unit prices, discounts, a free shipping progress bar, an order note, and accelerated checkout buttons.

## Product metafields
Create these product metafield definitions (namespace `diamond`) in **Settings > Custom data > Products**. They fill the specifications block, the subtitle and the product card details.

| Name | Key | Type |
|---|---|---|
| Diamond type | `diamond.type` | Single line text |
| Shape | `diamond.shape` | Single line text |
| Carat weight | `diamond.carat_weight` | Single line text |
| Total carat | `diamond.total_carat` | Single line text |
| Color | `diamond.color` | Single line text |
| Clarity | `diamond.clarity` | Single line text |
| Cut | `diamond.cut` | Single line text |
| Setting | `diamond.setting` | Single line text |
| Metal | `diamond.metal` | Single line text |
| Metal weight | `diamond.metal_weight` | Single line text |
| Certificate | `diamond.certificate` | Single line text |
| Certificate number | `diamond.certificate_number` | Single line text |
| Certificate URL | `diamond.certificate_url` | URL |

## Selling internationally
Add countries in **Settings > Markets** and languages in **Settings > Languages**. The country/region and language selectors appear automatically in the footer and mobile menu once you have more than one. All storefront text can be translated in **Online Store > Themes > Edit default theme content**.

## Customer accounts
The header shows Shopify's account icon. Customers can sign in without leaving the store, and see their orders and profile. Change the links in the account menu in **Content > Menus > Customer account main menu**.

## Support
- Documentation: [https://appiallc.github.io/ovelle-docs/](https://appiallc.github.io/ovelle-docs/)
- Support: [contact form](https://appiallc.github.io/ovelle-docs/support.html) or [jp738317@gmail.com](mailto:jp738317@gmail.com), replies within 2 business days

Before contacting support, please include your store URL and a description or screenshot of the issue.
