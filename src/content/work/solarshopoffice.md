---
title: SolarShopOffice
subtitle: A solar store, and the tools to run it.
summary: I designed and built SolarShopOffice's online store and the back office behind it, on a custom WordPress theme and plugin. Over 90 products were imported rather than typed, delivery is priced by road distance, and the team works orders, enquiries and accounts from their own desks.
role: Scoped, designed and built it, end to end
status: Live. Online card payments and a storekeeping tool are next.
lenses: [Product, Web, Project Delivery]
facts:
  - value: '34'
    label: releases in 8 weeks
  - value: '92'
    label: products imported, none typed by hand
  - value: '4'
    label: tools for the team behind the shop
tone: lilac
order: 5
---

## The situation

SolarShopOffice sells solar panels, inverters, lithium batteries and accessories from a store in Lagos, and its engineers install complete systems. The business had an old website, no online shop, and no way to take or track orders online.

The owner wanted customers anywhere in Nigeria to be able to buy, but the team running the store had no system for orders, enquiries, deliveries or stock.

## My role

I scoped, designed and built it: a custom WordPress theme for the site and shop, and a custom plugin for everything the team uses behind it. I wrote the requirements with the owner, turned his catalogues and photos into content, and shipped every release. I built it with an AI coding assistant as my pair, which is how one person could ship 34 releases in eight weeks.

## The lens I brought

A shop is only as good as the team behind it. If an order lands and nobody sees it, or a customer pays and nobody can confirm the transfer, the website has made a promise the business cannot keep. So I designed for two people at once: the customer buying, and the person in the store fulfilling.

## Decisions I made

- **I built the back office first.** The team got a store desk that shows orders by stage (new, confirmed, ready for pickup, out for delivery), refreshes itself and flags new orders as they arrive. Moving an order to the next stage emails the customer. Customer enquiries go to a helpdesk with queues and templated replies. Staff only see the areas they work in, and customers get an account with receipts, statements and a support tab.
- **I imported the catalogue instead of typing it.** I made one inventory sheet the single format for products. The first catalogue came from a supplier's website, so I extracted it into that sheet: 56 products with specifications, photos and prices. When the owner became an approved Sungrow distributor, he sent a PDF catalogue. I read its specification tables into 36 more products, cut product photos out of the PDF and attached each family's datasheet. The store adds them itself on the next admin visit. Reading the tables closely also surfaced an error in the manufacturer's own catalogue, which we passed back to the distributor.
- **I priced delivery the way Lagos actually moves.** I researched how Nigerian solar stores charge for delivery. The first flat fee meant a single cable cost ₦15,000 to deliver, and the owner rightly pushed back. Delivery now depends on what is in the box: small items are priced by road distance from the store, like a dispatch rider; panels, inverters and batteries go by van at a fixed fee; orders over ₦500,000 deliver free; and outside Lagos the team confirms the fee before dispatch. If the map cannot find an address, checkout falls back to the flat fee rather than blocking the sale.
- **I designed the moment after payment.** Most customers pay by bank transfer, so the confirmation page tells them exactly what to do next: the amount, the order number to use as a reference, each account number with a copy button, and a WhatsApp button that sends proof of payment with the order number already filled in.
- **I made every change safe to ship to a live store.** Each release updates itself the first time an admin opens the dashboard: products, photos, pages and settings are added once, and nothing the team has edited is overwritten. The client uploads one file and opens the dashboard.
- **I left the client in control.** Every page's wording and photos are editable where they appear, and the home page has a reusable promotion banner with an on and off switch, a position and optional start and end dates, so the owner can launch a brand or a sale without me.

## What happened

The store is live with over 90 products imported from two very different sources, delivery and pickup at checkout, and a back office the team uses for orders and enquiries. Card payments are ready to switch on as soon as the client's payment account is approved.

The next phase is a storekeeping tool. The owner wants the website to know what is on the shelf, so I am scoping a tablet app for the storekeeper that records goods in and out, runs a daily count and keeps the website's stock accurate.

## What I learned

- **Scope is a product decision too.** Importing the catalogue was not in the brief. I did it because it was faster for me than for the team, and it made the launch possible. Next time, I would agree extra work and its cost before starting, not after.
- **Ask how the business actually runs before you build.** The first delivery model looked tidy and made no sense for a ₦5,000 cable. The right answer came from how dispatch riders in Lagos really price a trip.
- **A fix is not finished until it survives deployment.** I corrected a project that was wrongly labelled as rooftop, but the correction only ran once, and the live site still showed the old wording. Now corrections check themselves on every admin visit and clear the page cache afterwards.
- **AI changes what one person can ship.** Pairing with an AI coding assistant let me work at the pace of a small team, while the judgement about what to build, and for whom, stayed mine.
