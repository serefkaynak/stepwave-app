<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stepwave-dark.svg">
  <img src="stepwave.svg" alt="Stepwave" width="440">
</picture>

Stepwave tells you whether something moves at home by watching how much your WiFi signal swings. There is no camera and no extra
hardware, a Mac on WiFi is enough. It sits in the menu bar as a small house, and it can pass the word on: as a notification, to
your phone, or to Home Assistant.

| | |
| --- | --- |
| **Price** | Free |
| **Needs** | macOS 11 or later and [Node.js](https://nodejs.org/) 18.17 or later. The download is about 1 MB |
| **Checked by Apple** | Signed with a Developer ID and notarized |
| **Asks for** | No account and no password. Permission to show notifications, once you turn messages on |
| **Sends out** | Nothing, until you give it an address for messages or an MQTT broker. No cloud, no telemetry |
| **Notices** | Motion. Not a person who sits still, not who it is, not how many |
| **Is not** | An alarm system, or a way to look after someone. See [Limits](#limits) |

**[Download Stepwave for the Mac](https://github.com/serefkaynak/stepwave-app/releases/latest)** · **[Website](https://serefkaynak.github.io/stepwave-app/)**

This manual in other languages: [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

![The page during motion: a red headline, the signal strength of the last two minutes, and a figure in a 3D model of the home](panel.png)

*The page during motion, here with simulated data.*

## Install

1. Download `Stepwave-<version>-mac.zip` from the [latest release](https://github.com/serefkaynak/stepwave-app/releases/latest).
2. Unpack it and move **Stepwave** to your Applications folder.
3. Open it. macOS asks once whether you want to open an app from the internet.
4. Stepwave first asks who else lives with you, see [The people you live with](#the-people-you-live-with). Then it starts
   measuring.

Stepwave needs macOS 11 or later and [Node.js](https://nodejs.org/) 18.17 or later. It tells you if it cannot find Node.js.

The app is signed and notarized, so Apple has checked it for known malware. There is no download for Windows or Linux.

So far the app was tried on one MacBook with Apple silicon and macOS 27. The part for Intel Macs is built along but was never
run, and nobody has listened to the voice prompts of the test in the window of the app yet. If something does not work on your
Mac, please [open an issue](https://github.com/serefkaynak/stepwave-app/issues) and say what happened.

## Use

1. **Put the Mac down in a fixed spot,** on a table and not on your lap. The path you walk should run between it and the
   router. The Mac has to be connected to WiFi, even if you use a cable for internet.
2. **Walk around for 10 seconds.** The page says "Motion" if the signal sees you. This works a few seconds after the start. If
   nothing happens, move the Mac or connect to the router's other band.
3. **Run the test (3 minutes)** to find out how often Stepwave is right. Voice prompts tell you when to stand still and when to
   walk. If walking shows only weakly, the test also lowers the threshold. A round that loses too much signal is repeated.
4. **Start the empty-home recording (30 minutes)** as you leave. If the empty home causes false alarms, the threshold goes up.

## The app

<img src="icon.svg" alt="The app icon: a house with a signal inside" width="96">

Open it like any other program. Stepwave appears in the Dock, shows the page in a window of its own, and puts a small house in
the menu bar.

- **The icon moves when something moves.** During motion the signal inside the house turns red and grows, in the Dock and in
  the menu bar. The house is dimmed while Stepwave cannot tell, for example during a test.
- **A blue dot says that it measures.** For as long as readings arrive, the dot inside the house in the menu bar is blue and
  pulses. When none have arrived for 3 seconds, for example because WiFi is off, the dot is plain and stands still.
- **A click on the house opens a panel** with what is going on right now and the settings you reach for most, so the window
  can stay closed.
- **It can send messages** when something moves, see [Messages](#messages). It sends none until you pick a time.
- **Closing the window does not stop it.** Stepwave keeps measuring. The Dock icon goes away and the house in the menu bar
  stays. To get the window back, open the app again or click **Open Stepwave** in the panel.
- **To stop it,** press ⌘Q or click **Quit** in the panel.

If the Mac is set to reduce motion (**System Settings › Accessibility › Motion**), the icons stand still and show the whole
signal, or the full blue dot, instead.

### The panel

<img src="menu-panel.png" alt="The panel below the house in the menu bar: No motion, the signal of the last two minutes, the latest motions, and the settings" width="300">

| In the panel | What it does |
| --- | --- |
| The headline and the two traces | "Motion" or "No motion" and since when, with the signal strength and the activity of the last two minutes |
| **Latest motion** | The three latest motions, with their room once the rooms are known |
| **Signal source** | Switches between the sources below |
| **Sensitivity** | The same slider as on the page |
| **Tell me about motion** | Never, always, or between the two times set in the window. Shown once messages have somewhere to go |
| **Record the empty home (30 minutes)** | Start it as you leave. While it runs, **Stop the recording** takes its place |
| **Cancel the test**, **Cancel the room walk** | Shown instead while one of them runs. Both are started in the window, because they need its voice prompts |
| **Open at login** | Starts Stepwave whenever you log in to the Mac, without the window |
| **Open Stepwave** | Shows the window with the whole page |
| **Quit** | Stops measuring and removes the house |

The panel closes at a click anywhere else or at another click on the house. A right click on the house opens a short menu
with **Open Stepwave** and **Quit Stepwave**. The panel is light or dark like the rest of the Mac.

Not tried yet: Esc to close the panel, the panel on a second screen, and logging out and in again after **Open at login**.

## Messages

Under **Settings** in the window, **Messages** decides when Stepwave speaks up by itself. It says nothing until you pick a time.

| Setting | What it does |
| --- | --- |
| **Tell me about motion** | **Never**, **Always** (switch it on as you leave and off when you are back), or **Every day between** two times, 23:00 and 07:00 unless you change them. The panel has the same switch |
| **Only motion that lasts** | Leaves out motion that is over within 5, 10 or 20 seconds. A pet that walks by is often gone sooner than a person. Stepwave cannot tell the two apart, this only drops what is short, whoever it was. The message then comes that much later |
| **At most one message every** | 1 to 60 minutes, 10 unless you change it. Motion in between is still in the history |
| **Tell me when nothing has moved for** | A message after 4, 8, 12 or 18 hours without motion, at any time of day. Only time in which Stepwave was measuring counts: not while the Mac slept or WiFi was off |
| **Notifications on this computer** | A notification of macOS for each message. macOS asks once whether Stepwave may show them. If you said no, allow it under **System Settings › Notifications › Stepwave** |
| **And to this address** | Every message also goes to this web address by POST, see below. Off while it is empty |
| **Send a test message** | Sends one right now, to check that it arrives. The line below says how it went |

A message says "Motion at home" and since when, or "No motion for 8 hours" and when the last motion was. With a simulated
signal it begins with "Simulation".

The quiet message cannot stand in for looking after a person. Stepwave misses someone who sits or lies still, so "no motion"
never means "nobody there" or "something is wrong", and a message that does not come never means that all is well.

### To your phone, through a web address

Stepwave has no server and no app for the phone. To reach your phone it hands each message to an address you choose, and a
service of your choice takes it from there. The message leaves your Mac at that moment, and goes to that address only.

| Service | Address | Sent as |
| --- | --- | --- |
| [ntfy](https://ntfy.sh/) | `https://ntfy.sh/<a topic name that is hard to guess>` | plain text |
| A Telegram bot | `https://api.telegram.org/bot<token>/sendMessage?chat_id=<chat>&text={text}` | either |
| Home Assistant, webhook trigger | `http://<home assistant>:8123/api/webhook/<webhook id>` | JSON |

Stepwave puts the message where the address says `{text}`. As plain text, the body of the request is the same sentence. As
JSON it looks like this:

```json
{
  "app": "Stepwave",
  "event": "motion",
  "title": "Motion at home",
  "text": "Motion at home. Since 23:41.",
  "detail": "Since 23:41.",
  "at": "2026-12-25T20:41:07.000Z"
}
```

`event` is `motion`, `quiet` or `test`. `title`, `text` and `detail` come in the language Stepwave speaks. With rooms set up and a walk that worked, `room` names the most likely one.

Anyone who knows the address can read along or send messages of their own, so treat it like a password. It is kept in
`preferences.json`, see [Your data](#your-data).

Tried so far: sending as JSON, as plain text and with `{text}` to a receiver on the same Mac. Not tried yet: ntfy, Telegram
and Home Assistant themselves, and whether the notification of macOS really appears.

### Home Assistant, through MQTT

Under **Settings › Home Assistant**, enter the address of the MQTT broker that Home Assistant uses, for example
`mqtt://192.168.1.10`, or `mqtts://` for a broker that speaks TLS, with user name and password if it asks for them. Stepwave
then appears in Home Assistant by itself, as a device called **Stepwave** with one motion sensor.

| Topic | Says |
| --- | --- |
| `stepwave/<id>/motion` | `ON` during motion, `OFF` otherwise |
| `stepwave/<id>/available` | `online` while Stepwave measures. `offline` while it cannot tell (no readings, a test is running) or does not run, so that an automation does not take silence for calm |
| `homeassistant/binary_sensor/stepwave_<id>/motion/config` | What Home Assistant needs to set the sensor up by itself |

`<id>` is made up once for your copy of Stepwave. **Settings** shows both topics, so any other program that speaks MQTT can
use them too. All three are kept by the broker, so that whoever connects later learns the current state.

The line under the form says whether the broker took the connection, and if not, why. If it is lost, Stepwave tries again by
itself. The password is kept in `preferences.json`, readable for your user only, and is never shown again.

Tried so far: with a Mosquitto broker on the same Mac, with and without a password. Not tried: Home Assistant itself, and a
broker with TLS.

## Language

Stepwave speaks English, Turkish, German, French and Japanese. It follows the language of your Mac. To pick another one:

- **Settings › Language** in the window changes the page, the panel, the messages and the voice of the test.
- The menus of the app itself follow macOS: **System Settings › General › Language & Region › Applications** sets a language
  for Stepwave alone.

The translations were made by machine and have not been checked by native speakers yet. If something reads wrong, please
[open an issue](https://github.com/serefkaynak/stepwave-app/issues). The voice prompts use the voice macOS has for that
language. Not tried yet: the prompts in any language but English.

## Signal sources

You pick the source under **Settings** in the window or in the panel. Each source keeps its own test, settings and history.

| Source | Measures with | Tried so far |
| --- | --- | --- |
| **Mac, staying on WiFi** | The WiFi connection of the Mac. WiFi keeps working | At home on a MacBook |
| **Cisco AP**, experimental | A Cisco access point in sniffer mode, see below | Only with a stand-in for the access point |
| **Mac, listening mode**, experimental | Does not work from the app yet: macOS asks for a password that the app has no place for | |

The experimental sources are hidden until you tick **Show the experimental sources** under **Settings**. They listen to every
device on the WiFi channel, also to those of other people, and they were tried far less. Use them on your own network only,
and tell the people whose devices are on it. Listening on a network that is not yours is against the law in many countries.

## Rooms in 3D, with a Cisco access point

**Experimental.** Which room the motion is in was so far only checked in a simulation. Take it as a guess.

The Mac's own connection is a single signal: the one between the Mac and the router. An access point in sniffer mode measures
every packet heard on the channel. Each device that stays in place (router, TV, camera, printer) becomes a separate link that
watches the path between it and the access point. Phones, watches and laptops use random addresses and are skipped. Taken
together, those links show which room the motion is in.

A listener hears the packets of everyone on that channel, also of neighbours and guests. Stepwave reads only how strong each
packet was and never looks inside, but that is no permission: use it on your own network only.

This works with access points such as the C9130AX behind a Catalyst 9800 or AireOS WLC. **An embedded WLC (EWC) does not
work.** If the WLC runs inside an access point (its page says "Embedded Wireless Controller"), Cisco does not support sniffer
mode. **Use a spare access point,** because nobody can connect to one in sniffer mode.

1. **Place the access point** away from the router, so that the paths you walk run between them.
2. **Turn on sniffer mode on the WLC.** Use the channel of your router and the IP address of the Mac running Stepwave. The
   page shows that address. The WLC has to be able to reach it.

   Catalyst 9800 (the access point rejoins a few minutes after the mode changes):

   ```
   ap name <AP> mode sniffer
   ap name <AP> dot11 5ghz slot 1 sniff <channel> <IP address of the Mac>
   ```

   AireOS (for 2.4 GHz, write `802.11b` instead of `802.11a`):

   ```
   config ap mode sniffer <AP>
   config ap sniff 802.11a enable <channel> <IP address of the Mac> <AP>
   ```

3. **Pick Cisco AP as the signal source.** Once packets arrive, the list "Devices being heard" fills up.
4. **Arrange the rooms.** Name up to 6 rooms and drag them into place. The plan is only for the picture.
5. **Walk the rooms (about 5 minutes).** Voice prompts send you from room to room, several times over. Each visit is then judged
   by a model that has not seen it. Only if it picks the right room far more often than guessing would, a figure appears.

From then on the figure stands in the most likely room, the floors show how likely each room is, and the list of motions names
the room. Good to know:

- **The figure is not a picture of you.** Its steps are decoration. Signal strength shows neither the exact spot nor the posture.
- With several people moving, it shows the most active place. A change of room shows after about 5 seconds.
- It needs devices that stay in place in different rooms: TVs, speakers, smart plugs, cameras. Four or more is a good start.
- Walk the rooms again after moving the access point, large furniture or one of those devices.
- So far this was only checked on simulated homes with walls and reflections, not in a real one. The result of your own walk is
  the number that counts.

When you are done, set the access point back to `local` mode (`ap name <AP> mode local` or `config ap mode local <AP>`).

If no packets arrive: is UDP 5000 open from the WLC to the Mac, does the firewall block node, does another program use that
port?

## How it decides

The signal is read 10 times per second. Every half second Stepwave measures how far it swung during the last 8 seconds, in dB.
Readings are averaged over half a second first, because cards flicker between two neighbouring values even when nothing moves.

That swing is compared with the quiet level: the calmest tenth of the last 30 minutes. 1× is quiet. At 3× the page reports
motion (2× with an access point), and after 10 calm seconds the motion ends. The quiet level is learned while Stepwave runs. That
is why it needs no test, copes with someone moving right from the start, and adapts when the Mac or a device is moved.

With an access point this happens for each device separately. A person is in one place at a time, so the score combines the 3
most active links.

The test switches nothing off. It compares 4 rounds of standing still with 4 rounds of walking, and judges each pair of rounds
with a threshold chosen without that pair. One disturbed round does not spoil it.

## Limits

- It detects motion, not presence. Someone who sits still or sleeps is invisible.
- It cannot tell how many people there are or who they are, and it cannot tell a person from a pet.
- It misses motion. What happens away from the line between the Mac and the router changes the signal least, and is the first
  to go unnoticed.
- Pets, fans and curtains can cause false alarms. So can whoever sits at the Mac: movement right next to it counts most. It
  works best on a Mac that stays in one place and that nobody is using.
- Walls do not stop it. Movement in the next room or at the neighbours' can show up. Lower the sensitivity if it does.
- The usual thresholds rest on little evidence so far: 3× on recordings from one home and one office, 2× on simulated homes.
- macOS reports the connected signal coarsely, in steps of 1 dB, and some cards rarely refresh it. On some Macs this does not
  work at all. The test is there to find out.
- It is not an alarm system and it does not look after anyone. Do not rely on it to catch a burglar or to watch over a person
  who needs care.
- It only measures while the Mac is awake and on WiFi.

## The people you live with

Stepwave says something about everyone at home: when they get up, when they are out, when they come back. Before its first
start it therefore asks who else lives with you.

- **Tell them before you turn it on,** and whoever stays for longer. There is a [note for them](https://serefkaynak.github.io/stepwave-app/note.html)
  that says what Stepwave does and what it cannot do. **Settings** has the same note to copy.
- **Do not use it to watch someone who does not know.** In many countries that is against the law, and it is not what Stepwave
  is for.
- The house in the menu bar is there for them too. Stepwave has no setting that hides it.
- The list of motions can be cleared, but not without a trace: the page then says when that was done.

## Your data

Everything stays on your Mac, in `~/Library/Application Support/Stepwave`, and the page only opens on this Mac. There is no
account, no cloud and no telemetry: Stepwave has no server to send anything to.

Something leaves the Mac only once you connect it yourself, see [Messages](#messages): each message to the web address you
gave, and the state of the motion sensor to your MQTT broker. Both are empty until you fill them in.

`preferences.json` in that folder holds what you chose for the whole app: your answer about the people you live with, when to
send messages, the web address, and the address, user name and password of the broker. Only your user can read it.

Each source has its own folder there:

| File | Content |
| --- | --- |
| `settings.json` | Test result, quiet level, sensitivity, your rooms and their patterns |
| `events.jsonl` | Start, end, peak and most likely room of each motion |
| `trace/` | 10-second summaries for the 24-hour trace |
| `tests/` | Raw readings of the tests and room walks. Files that begin with `failed` show why one could not finish |
| `key.txt` | Random key that disguises device addresses |

With an access point, Stepwave never looks inside packets. Device addresses and network names appear on the page only. The files
contain identifiers that were scrambled with the key.

What the app has to report while it runs goes to `~/Library/Logs/Stepwave.log`.

## Remove it

1. Turn off **Open at login** in the panel, if you turned it on. That removes
   `~/Library/LaunchAgents/io.github.serefkaynak.stepwave.plist`.
2. Quit Stepwave and move it from Applications to the Trash.
3. Delete `~/Library/Application Support/Stepwave` and `~/Library/Logs/Stepwave.log`.

## About

Stepwave is free to use. The app carries its license and the licenses of the software inside it: right-click Stepwave in
Applications, choose **Show Package Contents** and look in `Contents/Resources`.

The logo is drawn with [Anybody](https://github.com/Etcetera-Type-Co/Anybody), a typeface that runs from narrow and heavy to wide
and light. That is how a footstep turns into a wave. The page and the website are set in Atkinson Hyperlegible Next.
