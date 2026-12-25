**English** · [Español](README.es.md)

<h1 align="center">OurWorship</h1>

<p align="center">
  <strong>The music, the readings and the cameras, ready in one place.</strong><br>
  Put the lyrics on screen, follow the service and share it with those who are far away.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

Nobody wants to be looking for a file while everyone waits to sing. OurWorship lets you put everything in order
beforehand, and during the service one large button that says what comes next is enough.

## What you can do

- **Show lyrics one verse at a time.** Repeat the chorus, skip a verse or clear the screen with one button.
- **Take the lyrics to the projector.** The same button moves them in the room and on the stream, or in the room only. You choose
  the colours and the size; while people come in it shows today's order, and the singers get their own monitor.
- **Save each song once.** It is there every week, and the ones you had in another program come in together. Afterwards,
  the list of what was sung is ready for your licensing report.
- **Protect the silences.** Mark the moments of prayer: the screen stays clear and nothing comes up by mistake.
- **Cover what is not streamed.** A private while is covered for people at home, picture and sound, and in the room
  everything goes on.
- **Look after anyone who does not want to appear.** Faces can be covered on the stream. It helps, and does not replace
  asking for permission.
- **Print today's sheet.** The order, the readings and who reads each one, on a sheet to hand out.
- **Settle the weekly stream.** Enter your schedule once, and the stream for the next service is set up on YouTube
  or Facebook. Going live is up to you.
- **Repeat last week.** One tap gets it ready for the next date, back at the start.
- **Finish calmly.** Picture and sound are covered before you end, so nobody hears the chat afterwards.
- **Give the family just the vows.** Each moment is noted while recording, you can mark it with one tap, and at the end you
  separate it into its own video, with the same quality.
- **Stream in private.** A wedding or a funeral goes to YouTube with a link that only its guests receive,
  and its page is closed too.
- **Offer a page to follow the service.** The video, the order, the notices and the times, with text people can
  enlarge. It can be seen while the program is open, and you can save it to upload to your community's site.
- **Hand over to someone else.** A nine-point list says what is missing before you start, for whoever is doing it
  for the first time.
- **Ask for what you need in plain words.** "Find this week's readings and put them in order", "Add an opening
  song". The built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a service, not from a blank screen

| Template | When to use it |
|---|---|
| **Service** | Songs, readings and a message, in your community's own order |
| **Worship service** | Lyrics on screen and a message |
| **Mass** | Readings, hymns and homily |
| **Wedding** | Entrance, vows and family far away |

Six steps take you from the songs to the recording: prepare, music, the room, the stream, test, finish.

Four themes change the whole look with one click: Stained glass, Violet, Stone and Night.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

Songs and their lyrics may be protected by copyright. Check that you may show and stream the ones you use.

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/ourworship.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourworship/BASE)"
make deps
make app VERSION_ARCHIVO=../ourworship/version.json BUILD_DIR=build/ourworship
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurWorship is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
