KudiRecords v2: Interactive Demo
A mobile first web demo of KudiRecords, a bookkeeping product designed for Nigerian market traders who keep handwritten ledgers.

Traders snap a photo of their ledger page, confirm AI prepared records, then ask questions in their own language: "Who dey owe me?" They hear answers spoken back in Nigerian Pidgin, Yorùbá, Hausa and Igbo.

Live demo
Try the demo here: https://hibeeeekay.github.io/kudirecords-v2/

Features in this demo
• 📸 Snap your ledger: camera capture on mobile, or choose a photo from the gallery. No typing needed.
• 🎤 Ask Kudi (voice): spoken questions and answers in Pidgin, Yorùbá, Hausa, Igbo and English over the trader's confirmed records: who owes money, today's sales and profit, low stock, number of customers, and reminder drafts.
• 💸 Expense entry: category buttons (transport, fuel, rent/levy…) that update profit and expected cash automatically.
• 📦 Products and stock: add products with cost and selling prices, search many products, count stock down with the Sold 1 and Spoilt buttons, plus low stock warnings.
• 🌙 Cash up check: enter the cash counted in the drawer at closing and compare with the expected amount. Shortages are flagged the same night, and money taken from the shop for personal use can be recorded so it is not mistaken for a shortage.
• 🤝 Debtor tracking: who owes, how much, for how long, with one tap "Mark paid".
• 💬 WhatsApp reminder: tap the WhatsApp reminder button on a debtor card and the app writes a polite draft in the chosen language inside one preview box. The trader reviews it, then taps Open WhatsApp to send it herself from her own number, or taps Copy message and pastes it herself. Nothing is ever sent automatically.
• 📄 Income statement preview: generate a 1 month, 3 month, 6 month or custom date business income statement to present to a bank or cooperative. Available anytime the trader presses the button.
• 💰 Trader pricing: ₦100/day · ₦600/week · ₦2,300/month, positioned as a premium tier over a free capped plan.

How debtor messaging works
• The ledger provides the customer name, amount, item and date from the snapped page.
• A customer phone number is optional and separate from the ledger. The trader saves it once in her customer book, either when confirming a credit sale or at the first reminder. It is then reused for every future reminder to that customer.
• Without a saved number, the trader can still copy the draft and paste it into WhatsApp herself, send it by SMS, or call the customer.
• The reminder always comes from the trader's own WhatsApp number after she reviews and approves the words. KudiRecords never sends messages secretly.

Built with
• HTML · CSS · JavaScript (single file interactive app, no dependencies)
• Camera capture (<input capture>) for mobile ledger photos
• Web Speech API (speechSynthesis) with voice selection per language and graceful fallback
• Responsive mobile first UX designed for low literacy and local language users
• Local business logic: profit calculation, cash up reconciliation, stock decrement, statement aggregation

Notes
• This is a demo with sample data ("Mama Nkechi Provisions") built for pilot testing and presentations. Phone numbers in the demo are fake examples. Ledger reading is simulated in the demo. The production product pairs this interface with AI handwriting extraction confirmed by the trader, plus subscription payments.
• A first working prototype of the AI extraction flow was built separately with Bolt + Gemini (ledger photo/PDF → AI suggested transactions → review and confirm → CSV export). You can try that prototype here: https://kudirecords-sales-t-vkg9.bolt.host/#/home
