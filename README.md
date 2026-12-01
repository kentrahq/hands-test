# Kentra Hands test site (for Google's reviewer and Dante's own tests)

Four static pages that store nothing: sign-up (`index.html`), thanks (`thanks.html`), checkout (`checkout.html`,
which the add-on refuses: its address is a checkout page and it shows a price) and sign-in (`signin.html`, which it
hands back to the person). They must be served from **their own address, not
kentrahq.com**: the add-on never works on Kentra's own hosts (design §2.6 rule 2), and the server's `web-sites
--add` refuses them too. Suggested: GitHub Pages at `https://kentrahq.github.io/hands-test/` (an owner subdomain is
its own host), or any small static host Dante controls. The sign-up uses GET on purpose: static hosts such as GitHub
Pages refuse a POST, and nothing is stored either way (only test names are ever typed there). Dante's step: publish this folder there and add the
address to the reviewer account's website list (`web-sites --add`, a command that comes with the server half).
