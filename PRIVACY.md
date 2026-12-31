# IT-Deck NOVA privacy notice

For version 1.0.0. **[Русская версия](PRIVACY.ru.md)**

IT-Deck runs on your computer, and your phone talks to it over your home network. There are no accounts, ads, analytics or
telemetry. The program goes online only in the cases below.

## What leaves your computer

| Where | When | What is sent | How to avoid it |
| --- | --- | --- | --- |
| **GitHub**, update check | at every start | a request for the number of the latest version | Settings: switch off **Check for updates** |
| **GitHub**, dictation model | once, when you press the download button | a request for the files, from the page of the TinyASR model's authors | don't download the model |
| **MET Norway**, weather | while a phone shows a weather tile with a city | the coordinates of the city, rounded to about 1 km. The city itself is looked up on your computer | don't add a weather tile |
| **The site you named**, tile icon | when you press **Get the site's icon** | a request for its page and icon | choose another kind of icon |
| **itegin.com**, webcam address | when you set up the webcam, and later to keep the address working | see below | don't use the webcam, or set `DOMAIN_CERT=0` in `config.env` |
| **itegin.com**, withdrawn keys | at start, only if you entered an IT-Deck NOVA key | a request for a public list. The key is checked on your computer and never sent | don't enter a key |
| **Claude or Codex**, limits | from time to time, only if you connected them in Studio | IT-Deck starts the agent's program you already have, and that program contacts its own service under your sign-in. IT-Deck does not read your passwords or keys | don't connect the limits |

As with any request on the internet, the other end sees your public IP address. GitHub, MET Norway and other sites have rules of
their own. Tiles that open sites and programs work like an ordinary start.

## The webcam address

A phone gives its camera only to a page with a trusted certificate. So on the first webcam setup IT-Deck gets an address such as
`<id>.lan.itegin.com` that points to your computer inside your home network.

- **What is sent:** a random installation id, its secret, your computer's address in the home network (for example, 192.168.1.10)
  and a certificate request. The certificate's private key never leaves your computer.
- **What is stored:** the id, the secret as a hash, the home network address and the times of contacts and certificate orders. The
  record is deleted after 180 days without contact. Backups may keep it longer: 7 days on the server, up to 12 months on the
  author's home server, and up to five latest copies on the author's computer.
- **Your public IP address** is kept in memory to limit the rate of requests and is not written to this database. If a request
  fails, it may remain in the web server's error log.
- **What others can see:** the name `<id>.lan.itegin.com` stays in public certificate logs forever. Anyone who knows it can find
  your computer's address in your home network. It cannot be used to connect from the internet.

## What stays on your computer

- Decks, pictures, settings, access keys and logs.
- **Video from the phone.** It goes to the computer over the home network, with no server in between, and then to the app in which
  you chose the camera.
- **Your voice.** Speech is recognised on the computer. Neither the recording nor the text is saved to files: the text is typed at
  the cursor and put on the clipboard.

## Contact

Questions, or to have the record of your webcam address deleted: [open an issue](https://github.com/Itegin/it-deck/issues) or
write through [itegin.com](https://itegin.com). Issues are public, so don't put your installation id, keys or addresses there: say
that you need a private channel.
