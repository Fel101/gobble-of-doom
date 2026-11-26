GOBBLE OF DOOM — a Thanksgiving Day horror bowling nightmare
==========================================================

You are the turkey. They are the stuffing.

Play online at https://fel101.github.io/gobble-of-doom/

A self-contained Three.js bowling game. No server, no install, no external
assets: all textures and sounds are generated procedurally at runtime.

THE ALLEY
---------
Five full lanes run side by side under one roof: lane surfaces, gutters,
ball returns, foul lines, arrows, pin decks, masking units and lane-number
signs. The other four lanes have their own racks of tiny, trembling pilgrims
with glowing eyes. You bowl on the center lane.

HOW TO PLAY
-----------
Open the online game in a browser with WebGL. To play offline, open index.html
and keep three.min.js in the same folder.

Click BEGIN THE FEAST (or press Enter / Space) to start.

CONTROLS
--------
A / D  or  Left / Right   aim the ball
W / S  or  Up / Down      shift your stance across the lane
Q / E                     hook / spin
Hold Space or left mouse  charge power (meter sweeps up and back)
Release                   roll the ball
Esc                       cancel a charge
M                         mute / unmute
R                         restart

On touch screens: tap and hold the lane to charge, release to roll; drag to aim.

SCORING
-------
Standard ten-pin scoring over ten frames:
  * strike (X)  — all ten on the first ball, plus the next two rolls
  * spare (/)   — all ten across two balls, plus the next roll
  * open frame  — simple pin count
The tenth frame awards bonus rolls after a strike or spare.

The rack resets between frames and for eligible tenth-frame bonus rolls.
Fallen pilgrims stay down for the second ball on the same rack. Any pilgrim struck by the ball bursts
in a spray of blood that pools and spatters across the deck; the stains linger
until the rack is reset.

THE FLOCK
---------
Five creepy turkey friends stand around the approach, bobbing, flapping and
gobbling. They get louder and more frantic while your ball is rolling and
after a big hit. Listen for them.

THE PINSETTER
-------------
Between turns a cast-iron pinsetter table drops from the ceiling on two guide
rails. Ten steel grabber heads slide across its underside, telescoping rods
drop, and the claws clamp the fallen pilgrims by the ankles. The table then
rises with the whole catch dangling and swaying beneath it, reels them up into
the machine, and returns to the rafters before your next ball. The warning
beacon spins, the deck light goes red, and the work light picks out every
body. Standing pilgrims are left untouched for the second ball.

TECH
----
- Three.js r160 (local three.min.js, UMD build, see THREE-LICENSE.txt)
- Canvas-generated textures (lane, deck, walls, posters, turkey feathers,
  pumpkins, banner, ball, film grain)
- WebAudio-generated ambience, creaks, whispers, rolls, screams, gobbles,
  strikes, spares and game-over stingers
- Custom lightweight physics for the ball, pilgrims, chain reactions and gutters
- Live CCTV inset of the stuffing deck and the flock's celebrations
- Scorecard, gobble/power and hook meters, best score saved in localStorage
- Responsive desktop and touch layouts

Best score is stored under the key "spareNoOneBest".

Happy Thanksgiving.
