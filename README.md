# eQ Care – design prototype

Clickable prototype of the eQ Care redesign in the eQ Commerce look.

- **Office (admin):** Today dashboard, Bookings with a four-step "New booking", Customers, Services, Invoices, Settings (wash sites, team & PINs, Fortnox, plan, customer emails, company details), Reports, Audit log and Email log.
- **Wash-bay tablet:** PIN unlock, pick the wash, wash in progress, wash complete. Open it from "Open console" in the top bar.

All names and numbers are demo data. Everything is in one file, `index.html`. Nothing needs to be built.

## Type scale (locked)

eQ Care uses only these 8 font sizes. New screens must use them too.

| Size | Use |
|---|---|
| 11px | Labels in CAPS, table headers, pills, counts |
| 12px | Small meta lines |
| 14px | Body, menu, buttons, tables, inputs |
| 18px | Box titles (Manrope 700) |
| 22px | Card numbers (Manrope 700) |
| 28px | Page title, biggest number (Manrope 700) |
| 32px | Tablet headline and PIN keys |
| 96px | Tablet wash timer only |

Fonts: Manrope for titles and numbers, Inter for everything else.

## Status colours (locked)

These colours mean one thing only, on every screen. Always show the word next to the colour (● Late), never colour alone.

| Colour | Status | Hex |
|---|---|---|
| Mint | Done | `#8fe6c3` |
| Orange | Washing | `#f0834e` |
| Gold | Waiting (vehicle is here) | `#f2c94c` |
| Violet | Late (vehicle not here yet) | `#c89bff` |
| Grey | Booked (not here yet, on time) | `#a9b3b8` |
| Red | Overdue or error (money and systems only) | `#ffa8a8` |

- A free bay has no status colour, only the word "Free".
- Charts and sparklines use neutral cyan `#8fdcf2`, never a status colour.
- Invoices follow the same meaning: Draft grey, Sent gold, Paid mint, Overdue red.
