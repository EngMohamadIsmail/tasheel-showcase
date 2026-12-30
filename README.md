# Tasheel

**An e-commerce platform that runs many independent stores from one core.**
Designed and built by [Mohamad Ismail](https://www.linkedin.com/in/eng-mohamad-ismail). This
repository shows the product and how it is built; the source code is private.

`Odoo 20` `Python` `PostgreSQL` `Next.js` `React Native` `Docker` `GitHub Actions`

| 75 | 600+ | 81 | 2 |
|:---:|:---:|:---:|:---:|
| custom Odoo modules | automated tests | paths in one REST API (OpenAPI), for the website and the app | languages, Arabic (right to left) and English |

Two stores are built on the same core: Haneen is live with customers, and Fazaah is a pilot, ready to launch:

| Fazaah, a car service center in Jeddah | Haneen, a gifts and stationery shop |
|---|---|
| ![Website of Fazaah: dark design, services and appointments](images/store-fazaah.jpg) | ![Website of Haneen: light design, products and made-to-order pieces](images/store-haneen.jpg) |
| Sells services: appointments, prices in riyals, and a workshop system behind the bookings | Sells products: variants, delivery, frames made to order |

## The problem

Selling a ready-made store usually means copying the code for each customer, and then fixing every
bug once per copy. In Tasheel, a store is not a copy. It is a small repository of settings (name,
design, dialect, currencies, delivery, payments, app identity) pinned to a version of the core. What
one store asks for becomes a setting, a general feature that is off by default, or a module of that
store alone.

## Architecture

```mermaid
flowchart LR
  subgraph repos [Repositories]
    core[Core: Odoo modules, website, app]
    s1[Store A: settings]
    s2[Store B: settings]
  end
  core -->|version tag| ci[GitHub Actions: tests, images]
  ci --> reg[(Container registry)]
  subgraph server [Server]
    caddy[Caddy, HTTPS]
    a[Store A: Odoo + Next.js]
    b[Store B: Odoo + Next.js]
    pg[(PostgreSQL: a database and a role per store)]
    panel[Tasheel Control]
  end
  reg --> a & b
  s1 --> a
  s2 --> b
  caddy --> a & b & panel
  a & b --> pg
  panel -. versions, health, backups .-> a & b
```

| Part | Built with | What it does |
|---|---|---|
| Back office and API | Odoo 20, Python, PostgreSQL | Catalogue, pricing, promotions, orders, appointments, wallet, delivery, notifications; a documented REST API (OpenAPI) |
| Website | Next.js, TypeScript | Ready-made designs, a home page built from sections, SEO |
| Mobile app | React Native, Expo | One code base, built with each store's own name, icon and address |
| Tasheel Control | Python, plain JavaScript | One panel for every store: health, versions, orders, backups, updates, new stores |

## Payments

Moyasar (mada, Visa, Mastercard, Apple Pay, STC Pay), Tabby, Tamara and cash on delivery, each a
module of its own over one shared gateway layer.

```mermaid
sequenceDiagram
  participant C as Customer
  participant T as Tasheel
  participant G as Gateway
  C->>T: Confirm the order
  T->>G: Open a payment for the exact amount
  G-->>C: The gateway's own page
  C->>G: Pay
  G->>T: Authenticated webhook
  T->>G: Read the payment back
  G-->>T: Status of the payment
  T->>T: Confirm only from this answer
```

- **No card data on the platform.** The customer pays on the gateway's page.
- **A webhook is a hint, not a proof.** Each call is authenticated, with a shared secret or a signed
  token, and only makes the platform read the payment back from the gateway.
- **The amount and the currency are compared too** before the order is confirmed.
- **Trial mode** walks through paid, refused and refunded orders before a store has its keys. Trial
  orders are marked and never reach the books.

The three gateways are built and tested against their published documentation. A store goes live with
one after the provider activates its account.

The Moyasar work is also available as an open-source Odoo module:
[odoo-payment-moyasar](https://github.com/EngMohamadIsmail/odoo-payment-moyasar).

## Appointments

A services store, such as a car service center, sells time instead of parcels.

- The customer picks the services, a free time, and leaves a name and a number, in one window
- Free times come from the working hours of each day and the number of customers served at once
- The time is checked again under a lock when the order is confirmed, so **the last place goes to one
  customer only** and the other is asked to pick again
- The team works from a calendar, where dragging an order moves its time

![The booking window of Fazaah: services, day, time, name and car](images/booking.jpg)

## A workshop behind the bookings

What only Fazaah needs is not in the core. It is a set of modules in the store's own repository, with a
second app for the team.

![The team app: the job card, an inspection item, photos and prices](images/workshop-team.jpg)

- A booking opens as one job card, and the status of the order follows the car
- The technician inspects, photographs and prices from a phone
- The customer approves each line from a private link, without an account. Work found later needs an
  approval of its own
- **Invoices to ZATCA**, the Saudi tax authority: Odoo signs and sends, and these modules add a background
  queue, resending of the same signed file when no answer comes, and the reason of a refusal in Arabic.
  Tested in the ZATCA sandbox, not connected to the real service

[More about Fazaah](https://engmohamadismail.github.io/fazaah/)

## Shipping, without a second parcel

An add-on connects a store to the API of a Syrian shipping company: its pickup centres at checkout, the
waybill, the label and the status of the parcel.

- The waybill is made when the order is handed to the courier, never at confirmation
- **Each request is recorded before it is sent.** If the answer is lost, the next try looks for the parcel
  first and does not create another
- When the company refuses a parcel, the order stays where it is and the team sees the reason
- Centres are refreshed every day, and statuses every 30 minutes

Built in December 2026 and installed on the live store.

## A shopping assistant that finishes the order

It works on the website, in the app and in the store's Telegram bot, and understands Syrian, Gulf and
standard Arabic, and English, written or spoken.

![Hanan, the assistant of Haneen, adds a planner to the cart; Musleh, the assistant of Fazaah, suggests two services](images/assistant.jpg)

- It adds to the cart, applies discount codes, and takes the whole order one question at a time. **The
  customer's own press confirms it**
- **Numbers come from the store.** An answer written by the language model is shown only if every number
  in it was given to the model; otherwise the store's own sentence is shown
- When the model does not answer, a second one is asked, and the store's own engine works without either
- The team gets on Telegram what it could not answer, and teaches it by replying

## Made to order, without an account

Haneen sells pieces made for one customer. She describes what she wants, adds a photo and chooses
where to talk.

- **On Telegram**, the bot confirms the number, creates the account and attaches the request to it
- **On WhatsApp**, the customer starts the chat with her request already written, so the store needs
  no paid messaging API
- **A number that is only typed never opens an account**: nobody has proved it is theirs
- The maker sets the price and the days by replying to the bot's message, and the customer approves
  and pays from a private link

## Tasheel Control

One page answers "is everything running, and does anything wait for me?". It updates a store to a
published version, takes backups, reads logs, builds and publishes a store's app, and prepares a new store from a
form.

![Every store on the server](images/control-stores.png)

| A store | A new store |
|---|---|
| ![Orders, version, app and backups of a store](images/control-store.png) | ![The form that prepares a new store](images/control-new.png) |

The panel can start only a fixed list of commands with checked arguments, and nothing typed in the
browser reaches a shell. It runs outside the containers behind the shared proxy, reads each store
with one read-only query, limits sign-in attempts, and supports two-factor codes.

![The core: its versions, modules and tests](images/control-core.png)

## Engineering decisions

| Decision | Why |
|---|---|
| Nothing about one store lives in the core's code | One fix reaches every store, and each store moves to a new version when it is ready |
| One PostgreSQL server, a separate role and database per store | Less to operate, and no store can open another's data |
| A deploy applies only the settings that changed | What the owner edited in the admin panel stays, unless that part of the store's settings file changes |
| Moving a store between deployment models is reversible | The script compares the data before and after, and goes back by itself if a step fails. It has moved a live store |
| CI runs every test on each push, and installs, tests and uninstalls modules on their own | A broken change shows at once, and a module cannot hide a dependency |

*The stores and figures in the Tasheel Control screenshots are invented. Haneen is a live store and Fazaah is a pilot for a real business, both shown with their owners' permission.*
