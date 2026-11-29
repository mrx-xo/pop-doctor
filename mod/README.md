# Pop Doctor

Pop tools for ReSkate & Reskate Animator, as modules you switch on and off. Pop Grader is the first one.
Pop Butler, a module that lifts lazy flip pops so they land clean, is still being built. It is not in this version:
it ships as a Thunderstore update once it is done.

![Pop Grader in the corner of the screen](https://raw.githubusercontent.com/mrx-xo/pop-doctor/main/docs/img/pop-grader-in-game.jpg)

## Pop Grader

A customizable display in the corner of your screen that tells you:

- the trick you did (includes grinds)
- which Animator Studio animation played (its file name), and the pack it comes from
- the pop grade: low, mid or high

![Four pops up close: low, mid, high, and a trick with no Studio animation](https://raw.githubusercontent.com/mrx-xo/pop-doctor/main/docs/img/pop-grader-close-up.png)

An F2 page holds every setting and the details of your last 10 jumps.

### Why?

when I was testing out different tricks from different packs, I found it really annoying to have to go into the animator, or even f2 menu to see what pack the last trick that I did came from, or what pop it was, especially when setting different animations for L,M and H. Also will be useful when wanting to confirm that different animations play for fakie and switch etc.

## You need two things

1. This plugin.
2. The Pop Doctor relay, a small program that runs beside the game.

Download the relay: https://github.com/mrx-xo/pop-doctor/releases/latest (the file named Pop_Doctor_Relay, under Assets).

The relay needs Node.js 18 or newer: https://nodejs.org (the LTS installer, all defaults).
### Why do I need a relay?
A plugin can only read its own data folder. What the Animator Studio plays is written in the game's log,
and the pack names are in your ReSkate.Tricks folder. The relay reads those and hands them to the plugin.
It reads ReSkate.log, ReSkate.Tricks and the trainer's settings file. It writes studio.json in this
plugin's data folder and remembers the game folder in %LOCALAPPDATA%\ReSkate\pop-doctor-relay.json
(on Linux and Mac: ~/.config/pop-doctor/relay.json). It does not go online.

Windows, Linux and Mac: the relay should run on all three. Not tested on either Mac or Linux, so shout if it acts up.

## Install

1. Install Pop Doctor from the launcher (GET MODS) and turn its plugin on when the game asks.
2. Install Node.js if you do not have it: go to [nodejs.org/en/download](https://nodejs.org/en/download) and grab the Windows installer (LTS), and then follow the installation.
3. Download the relay zip and unzip it anywhere, for example on your desktop.
4. Double-click "Start Pop Doctor Relay". A small window opens and stays open.
   On Linux or Mac: open a terminal in that folder and run `sh start-pop-doctor-relay.sh`.
5. Play. Pop a trick: the block appears bottom-left.

Start the relay each time you play. It can be started before or after the game.
The relay finds the game by itself and says which folder it took. Two installs? It follows the one you are playing.
If it finds nothing it asks: paste the folder that holds Skate.exe, or just start the game and it carries on.

## Without the relay

The block still shows the game's name for the trick. Before the relay has supplied any data,
the animation line says "relay not running". If the relay was used before and then stopped,
its saved data can remain and later pops may show "Stock" instead; this message does not confirm
that the relay is running.
Animation and pack details need the relay. Ordinary pops still get an estimated low, mid or high grade
from the upward speed at takeoff.

## Coming later: Pop Butler

Ever flick a kickflip with a lazy pop and watch the flip get rushed, or land in that deep crouch? Pop Butler lifts
that one pop just enough for the trick to land itself.

It is not finished, so it is not in this version. When it is done it lands as a Thunderstore update, and you get it
from the launcher like any other update.

## Settings

F2 > PLUGINS > Pop Doctor

- MODULES: each module's switch. Pop Grader is on to start with.
- SETTINGS: the corner, the layout (three lines, two lines, one line), the font, the size, the distance
  from the edge, hiding the block some seconds after a landing, which lines show, how the pop grade is written
  (dot, letter, short, word, pop, badge), the pack badge and its colours, the backing box, the grade colours.
- HISTORY: the last 10 jumps. Open one for its animation, flight and landing numbers.
- MISC: the speeds a stock pop is graded low, mid or high by. They settle on your own pops as you skate.

Settings are kept in the plugin's data folder: Mods\.reskate_plugin_data\<this plugin's folder>\settings.json

## What it asks for

- files: its settings, and the relay's studio.json, in its own data folder
- skater.read: air time, height and speeds of a jump
- skater.animation: only to read the game's name for the trick in the air; it plays and replaces nothing
- events.tricks, events.skater: when a trick lands, a pop leaves the ground, the board lands
- overlay: drawing the block
- menu: the F2 page

## Good to know

- The big letter is your pop. The small line is the animation file that played, named the way it sits in your
  ReSkate.Tricks folder. The Studio names a file after the trick and the pop it was made on, like "Hardflip mid",
  and a pack can play that file on any pop. So "Hardflip mid" next to an H is not a bug: you popped high, and that
  is the animation your pack plays for it.
- Animator Studio and the relay supply the animation details and the Studio's pop grade.
- When the Studio supplies no grade, ordinary pops use an estimate from upward takeoff speed. In testing the
  estimate matched the game's own grade on about 9 pops in 10. Slopes and Trainer settings can affect that estimate. The estimate adjusts as the plugin observes pops graded by the game;
  HISTORY identifies estimated grades as "by up-speed". Pops out of grinds do not use that estimate.
- A trick with no saved Studio animation shows as "Stock".
- The relay reads the Studio's log lines. After an Animator Studio update that rewords them, the relay may need
  an update too: the block then shows "Stock" or nothing where the animation goes.
- Fonts: Montserrat, Anton and Barlow (SIL Open Font License) and Permanent Marker (Apache License 2.0). Their licences are in the
  package, under text/licences.

## Something is off

- "relay not running": start the relay; its window must stay open.
- "Stock" on animations you know the Studio is playing: check that the relay window is still open,
  then pop again. Old relay data can remain after its window closes.
- The relay says the plugin is not in Mods: install the plugin; the relay looks again every 30 seconds.
- Nothing on screen: F2 > PLUGINS > Pop Doctor > MODULES > Pop Grader.
- The game's log (logs\ReSkate.log) names the plugin on every line it writes.
