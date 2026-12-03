# Venntel demo site

Clickable demo of a new website for Venntel, a Cape Town internet service provider.

Live: https://cmatonsi7.github.io/Venntel/

Everything is in `index.html` (HTML, CSS and JavaScript, no build step).

- Brand name, contact details, logo and payment provider live in the `CONFIG` object at the top of the script.
- Coverage data (`AREAS`), plans (`PLANS`), shop products (`PRODUCTS`) and FAQ (`FAQ`) are plain arrays in the same script.
- Checkout uses a mock payment adapter (`Payments`) ready for PayFast or Yoco.
- The help chatbot is rule-based (`Assistant.reply`) and can be swapped for an LLM call.

Demo content: internet plan prices and coverage are sample data.
