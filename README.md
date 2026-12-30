# UAE e-invoicing in our own style (clickable demo)

Invoices typed directly on the page, an e-invoice tracker, quotations, products, supplier bills, customers, VAT report, bank, employees, leave, payroll and end-of-service pay. English and Arabic, light and dark, desktop and phone.

All companies, people and figures are sample data, and nothing is sent to any real e-invoicing provider or bank. What you type is saved only in your own browser. The WhatsApp button opens WhatsApp with a prepared message; you choose whether to send it.
The sign-in only demonstrates roles and is not real security. The demo password is shown on the sign-in page.

When you change a script or style file, raise the `?v=` number in `index.html` so browsers load the new one.

Five ready-made themes plus any colour of your own, chosen from the Theme dropdown (Owner only). Each theme is one `[data-look]` line for light and one for dark at the end of `styles.css`.

Run locally: `node serve.js` and visit http://127.0.0.1:5177
