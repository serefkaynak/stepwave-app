<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stepwave-dark.svg">
  <img src="stepwave.svg" alt="Stepwave" width="440">
</picture>

Stepwave tells you whether something moves at home by watching how much your WiFi signal swings. There is no camera and no extra
hardware, a Mac on WiFi is enough. It sits in the menu bar as a small house.

**[Download Stepwave for the Mac](https://github.com/serefkaynak/stepwave-app/releases/latest)** · **[Website](https://serefkaynak.github.io/stepwave-app/)**

![The page during motion: a red headline, the signal strength of the last two minutes, and a figure in a 3D model of the home](panel.png)

*The page during motion, here with simulated data.*

## Install

1. Download `Stepwave-<version>-mac.zip` from the [latest release](https://github.com/serefkaynak/stepwave-app/releases/latest).
2. Unpack it and move **Stepwave** to your Applications folder.
3. Open it. macOS asks once whether you want to open an app from the internet.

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
| **Record the empty home (30 minutes)** | Start it as you leave. While it runs, **Stop the recording** takes its place |
| **Cancel the test**, **Cancel the room walk** | Shown instead while one of them runs. Both are started in the window, because they need its voice prompts |
| **Open at login** | Starts Stepwave whenever you log in to the Mac, without the window |
| **Open Stepwave** | Shows the window with the whole page |
| **Quit** | Stops measuring and removes the house |

The panel closes at a click anywhere else or at another click on the house. A right click on the house opens a short menu
with **Open Stepwave** and **Quit Stepwave**. The panel is light or dark like the rest of the Mac.

Not tried yet: Esc to close the panel, the panel on a second screen, and logging out and in again after **Open at login**.

## Signal sources

You pick the source under **Settings** in the window or in the panel. Each source keeps its own test, settings and history.

| Source | Measures with | Tried so far |
| --- | --- | --- |
| **Mac, staying on WiFi** | The WiFi connection of the Mac. WiFi keeps working | At home on a MacBook |
| **Cisco AP** | A Cisco access point in sniffer mode, see below | Only with a stand-in for the access point |
| **Mac, listening mode** | Does not work from the app yet: macOS asks for a password that the app has no place for | |

## Rooms in 3D, with a Cisco access point

The Mac's own connection is a single signal: the one between the Mac and the router. An access point in sniffer mode measures
every packet heard on the channel. Each device that stays in place (router, TV, camera, printer) becomes a separate link that
watches the path between it and the access point. Phones, watches and laptops use random addresses and are skipped. Taken
together, those links show which room the motion is in.

A listener hears the packets of everyone on that channel. On a network that is not yours, ask for permission first.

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
- It cannot tell how many people there are or who they are.
- Pets, fans and curtains can cause false alarms. So can whoever sits at the Mac: movement right next to it counts most.
- The usual thresholds rest on little evidence so far: 3× on recordings from one home and one office, 2× on simulated homes.
- macOS reports the connected signal coarsely, in steps of 1 dB, and some cards rarely refresh it. On some Macs this does not
  work at all. The test is there to find out.
- Do not use it as a burglar alarm.
- Tell the people you live with. The history shows when someone was up, and with an access point also in which room.

## Your data

Everything stays on your Mac, in `~/Library/Application Support/Stepwave`. Nothing is sent to the internet, and the page only
opens on this Mac. Each source has its own folder there:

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
