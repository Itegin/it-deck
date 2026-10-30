# IT-Deck privacy notice

Updated 30.10.2026.

IT-Deck runs on your PC, and your phone or tablet talks to it over your home
network. There are no accounts, no analytics and no telemetry: the app does not
report how you use it. It does make a few requests to the internet. They are
listed here with when they happen and how to switch them off.

## What leaves your PC

### itegin.com (the IT-Deck address service)

- **What it is for.** So your phone can open `https://<id>.lan.itegin.com:6767`
  with a trusted certificate and no profile to install. The name
  `<id>.lan.itegin.com` points to your PC's private LAN IP.
- **When.** On by default, but only after you first use the webcam. Until then
  IT-Deck sends nothing to itegin.com. On that first use it registers once,
  reports your LAN IP (again whenever the IP changes, checked every 12 hours)
  and orders a certificate, which it renews when it is about to expire. If the
  service has deleted your record (see below), IT-Deck registers again, which
  gives your PC a new id and a new address.
- **What is sent.** Registration sends nothing from your PC; the service gives
  your install a random id and a secret. The address report sends the id, the
  secret and your PC's private LAN IP (for example 192.168.1.10; other kinds of
  address are refused). The certificate order sends the id, the secret and a
  certificate request for `<id>.lan.itegin.com`, which carries a public key. The
  private key is made on your PC and never leaves it. As with any web request,
  the server sees your public IP address.
- **What is stored, and for how long.** An id, a hash of the secret, your LAN
  IP and two timestamps. Next to it the service keeps the times of your
  certificate orders (the id and when, to limit how often one id can order) and
  a note of which ids already received a first certificate. Order times are
  deleted after 7 days; the note is deleted with the record. A record is deleted
  after 180 days without contact from
  your PC; a PC that uses the webcam keeps it fresh by renewing its
  certificate. Until then it stays while the service runs, and it is in the
  owner's backups (7 days on the server; the copy on the owner's home server is
  kept for backup), so a deleted record can linger there a while longer. Your public IP is
  used only for rate limits, in memory, and is not written to the database or to
  an access log for these requests. The web server's error log can hold a client
  IP when a request fails. The service's container logs hold ids, not IPs: the
  last 3 files of up to 10 MB. The site's general web logs rotate daily and are
  kept 14 days.
- **What others can see.** `<id>.lan.itegin.com` is public DNS. Anyone who
  knows your id can look up the private LAN IP you reported. That address can't
  be reached from outside your network, but it says something about it.

### Let's Encrypt

Your PC does not contact Let's Encrypt. The address service orders the
certificate for you. Let's Encrypt publishes every certificate in public
Certificate Transparency logs, so the name `<id>.lan.itegin.com` (a random id)
becomes public for good.

### GitHub

- **When.** Once, when IT-Deck starts.
- **What is sent.** A normal HTTPS request to `api.github.com`: your public IP
  and a user agent like `IT-Deck/0.7.0`. Nothing from your PC or your decks.
- **Why.** To tell you that a newer release exists. GitHub's own policy applies.

### itegin.com (the key list)

- **When.** Only if you have saved an IT-Deck key in Settings. It happens when
  IT-Deck starts and right after you save a key. With no key nothing is sent.
- **What is sent.** A plain request for one public file (the list of withdrawn
  keys) with the user agent `IT-Deck`. Nothing about you, your PC or your key is
  in it; the server sees your public IP, as with any web request. If the request
  fails, your key keeps working.
- **The key stays on your PC** (`itdeck-key.txt` in `%LOCALAPPDATA%\IT-Deck`).
  It is checked on your PC and never sent anywhere.

### Open-Meteo (weather)

- **When.** Only if a deck has a weather tile. The forecast is fetched while a
  phone shows that deck, at most about every 10 minutes. A city search happens
  only when you search for a city in Studio.
- **What is sent.** The forecast request carries the coordinates of the city you
  chose, rounded to about 1 km. The city search carries the text you typed and
  the language. The request comes from your PC, so Open-Meteo sees your PC's
  public IP, not your phone's. Open-Meteo's own policy applies.

### Sites for tile icons

Only when you press "Get the site's icon" on a Website tile in Studio: your PC downloads the page and icon
of the site you entered. It also asks Google's favicon service
(`www.google.com/s2/favicons`) for an icon. Google receives the site's host as
you entered it (or where the page redirected to), with a port if the address
has one, and your PC's public IP. Nothing else is sent. Those sites' and
Google's own policies apply.

### Nothing else

IT-Deck makes no other requests to the internet. The "Project site" and
"Support the project" buttons open https://itegin.com in your browser: that is your own
visit, and the site has its own policy at https://itegin.com/privacy (in
Russian).

## What stays on your PC

- Your decks, tiles, scenes, settings and tokens.
- The webcam video. It goes from your phone to your PC over WebRTC inside your
  home network, with no relay server. It does not pass through itegin.com or
  anywhere else.
- Logs, in `%LOCALAPPDATA%\IT-Deck\logs`. They are never uploaded.
- The private key of your certificate, in `%LOCALAPPDATA%\IT-Deck\tls`.

## How to send less

Edit `config.env` in `%LOCALAPPDATA%\IT-Deck` and restart IT-Deck:

- `DOMAIN_CERT=0` turns the trusted address off. Nothing is then sent to
  itegin.com for the address service, and the webcam needs the local certificate
  profile on your phone.
- `UPDATE_CHECK=0` turns the update check off.
- Remove your IT-Deck key (Settings → IT-Deck key → Remove key → Save changes) and the key list is not fetched.

Without a weather tile there are no Open-Meteo requests; without pressing "Get the site's icon" there are no icon lookups.

## Contact

Questions, or to have your install's record removed from the address service:
iteginbt@gmail.com. Include your id, the part before `.lan.itegin.com`.
