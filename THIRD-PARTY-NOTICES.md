# Third-party notices

What IT-Deck is built from or talks to that belongs to someone else, and under which terms.
IT-Deck's own terms are in [`LICENSE`](LICENSE).

## NOVA desktop

The Windows desktop role adapts NOVA's Direct3D 11 and DirectComposition painter,
egui window integration and twelve colour palettes with permission from NOVA's
author, Kweekov on GitHub, granted on 2026-12-30.

IT-Deck reads installed Windows system fonts at runtime (Segoe UI Variable,
Segoe UI, Segoe UI Semibold, Segoe Fluent Icons or Segoe MDL2 Assets).
IT-Deck does not distribute these fonts.

## Logos and trademarks

All product names, logos and brands belong to their owners. IT-Deck does not claim any rights to them.

- A logo on a tile only shows which app or site that tile opens.
- IT-Deck is an independent project. It is not affiliated with, sponsored by or endorsed by any of these companies.
- The one-colour drawings come unmodified from [Simple Icons](https://simpleicons.org)
  (CC0-1.0). That licence covers the drawings, not the trademarks.
- Logos that Simple Icons does not carry are not redrawn by hand.

### If you own a mark or other material used here

If you would like something changed, credited differently or removed, please
[open an issue](https://github.com/Itegin/it-deck/issues) and name the logo or material.
No formal claim is needed. We want to settle such questions quickly and amicably, and will remove or replace
the material in the next version when its owner asks.

## Libraries in the program

IT-Deck is written in Rust. Its libraries are under permissive licences (MIT, Apache-2.0, BSD, ISC, Zlib, Unicode).
`THIRD-PARTY-LICENSES.txt`, shipped with the program, lists each one with its version and licence text.

## Webcam (Windows)

`itdeck-cam.exe` and `itdeck-vcam.dll` contain the components below, statically linked.
Their licence texts ship in the `licenses` folder.

| Component | Licence | Used for |
|---|---|---|
| [libdatachannel](https://github.com/paullouisageneau/libdatachannel) | MPL-2.0 | WebRTC |
| [libjuice](https://github.com/paullouisageneau/libjuice) | MPL-2.0 | finding the connection path (ICE) |
| [libsrtp](https://github.com/cisco/libsrtp) | BSD-3-Clause | media encryption |
| [usrsctp](https://github.com/sctplab/usrsctp) | BSD-3-Clause | data channels |
| [OpenSSL](https://www.openssl.org) | Apache-2.0 | encryption |
| [plog](https://github.com/SergiusTheBest/plog) | MIT | logging |
| [nlohmann/json](https://github.com/nlohmann/json) | MIT | messages |
| [VCamSample](https://github.com/smourier/VCamSample) by Simon Mourier, commit 58b6d4b | MIT | the virtual camera, adapted |
| [WIL](https://github.com/microsoft/wil) and [C++/WinRT](https://github.com/microsoft/cppwinrt) by Microsoft | MIT | Windows helpers |

libdatachannel and libjuice are used unmodified; their source is at the links above. H.264 is decoded by Windows itself, no codec is shipped.

The watermark and the text on the camera's waiting picture are images of words set in Cascadia Mono
(Microsoft, SIL Open Font License 1.1). No font file is shipped.

## Optional local dictation

[TinyASR and its en-ru-uk weights](https://github.com/dkaraush/tinyasr/tree/c2e03f26442ab2e4b9e14c3919a85eede2f86d84)
are used under [Apache-2.0](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/LICENSE).
Upstream credits [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet, CC BY 3.0)
for training data and [Silero VAD](https://github.com/snakers4/silero-vad) (MIT) for speech detection.
Both model files are downloaded on request.

## Pictures of the Anime preset

Two of the four pictures are fan art by [lyazgg](https://www.instagram.com/lyazgg/), shortened and
compressed. Used with the artist's permission; the rights stay with the artist.
The other two are the project's own drawings.

## Data and services

| Source | Terms | Used for |
|---|---|---|
| [MET Norway](https://api.met.no/) | CC BY 4.0 / NLOD, credited in Studio | weather |
| [GeoNames](https://www.geonames.org/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), adapted, credited in Studio | the city list |
