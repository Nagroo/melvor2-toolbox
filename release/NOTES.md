Built from 0bdc7da.

Add alert settings: sound alarm, per-alert switches

Settings now has an Alerts card with one row per alert (doing nothing,
crops need water, crops ready, animal space free, animals out of food,
your food almost gone) and three switches each: Sound, Flash the tab,
Show on dashboard. Defaults keep today's behaviour; sound starts off.

An alert with Sound ticked rings like an alarm, every couple of seconds,
until it is fixed or the player presses Silence on the new alarm bar. A
silenced alert rings again if it gets worse or clears and comes back.
Also adds mute-all and a volume slider, plus a test-sound button.
"Doing nothing" now warns immediately.

Saved in ui_state.alerts, so no server changes. The beeps are made in the
page with Web Audio, so no sound files are added.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
