# Daftar Al-Khair (دفتر الخير)

A free debt ledger for small shops: grocery stores, coffee kiosks, street stalls. The shop owner writes down what each customer takes on credit, records payments, and sends the customer a statement on WhatsApp in one tap.

I built it in Gaza. A lot of small shops here run on credit and keep everything in a paper notebook, and the apps that do this properly are paid. So I made a free one, dedicated to the memory of the martyrs.

> دفتر ديون مجاني للبقالات والبسطات وأكشاك القهوة. بتسجل الدين والدفعات لكل زبون، وبتبعتله كشف حسابه على الواتساب بضغطة. مجاني للجميع، صدقة جارية عن أرواح الشهداء.

**Try it:** https://mas770ur2005-cell.github.io/daftar-alkhair/

## What it does

- **Customers**: add customers with their WhatsApp number, search them, sort by who owes the most, by last activity or alphabetically
- **Debts and payments**: add a debt with quick item buttons (bread, milk, coffee...), record full or partial payments, see the running balance after every transaction
- **Account statements**: pick a date range and send the statement on WhatsApp, copy it, or print it
- **Daily statement**: one screen that lists everyone who had activity today, so you can send each of them their summary and see who you already sent to
- **Cash box**: money in and money out for the shop (sales, supplier payments, electricity/generator, etc.), plus debt payments collected that day
- **Reports**: new debts vs. paid debts for today, the last week or month, top 10 customers by debt, and customers who haven't paid anything in over a month
- **Backup**: download a backup file or copy it as text, and restore it later
- Arabic, right-to-left, made for phones, can be added to the home screen

## Privacy

There's no server and no account. Everything is saved in the browser on the shop owner's own phone (`localStorage`). That's also why the backup button matters: if the phone is lost or the browser data gets cleared, the data is gone unless you have a backup.

## Running it

It's plain HTML, CSS and JavaScript in one file, no build step and no dependencies.

```bash
git clone https://github.com/mas770ur2005-cell/daftar-alkhair.git
cd daftar-alkhair
python -m http.server 8000
```

Then open `http://localhost:8000`. You can also just open `index.html` directly in a browser. On first launch you can load demo data to see how it works.

## Files

```
index.html     the whole app (UI, logic, storage)
manifest.json  lets it install on the phone like an app
icon.svg       app icon
```

## Things I'd like to add

- Proper offline support with a service worker
- Export to Excel / PDF
- Sync between two phones (shop owner and a worker)
- More currencies and an English interface
- Reminders for customers who haven't paid in a while

If you want to help with any of these, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE). Use it, change it, give it to any shop that needs it.

---

Made by Mashhour Al Batran, computer engineering student at the Islamic University of Gaza.
