Just like in the base game, all the sounds and materials in Presence Footsteps can be easily extended and customised using your own resourcepack. Even the base mod, itself, uses a resourcepack internally to apply sounds for the base game.

This page is dedicated to providing all the details needed to create a new resourcepack for Presence Footsteps, from adding sounds to assigning blocks a material type. To make things easy to understand, the instructions have been divided into individual parts referencing each of the files available to modify with an overview provided first for anyone looking for a quick start.

## Resourcepack Structure / Overview

A typical resourcepack looks something like this:

<table>
<tr><td>Acoustics</td><td>assets/presencefootsteps/config/acoustics.json</td></tr>
<tr><td>Block Map</td><td><a href="https://github.com/Sollace/Presence-Footsteps/wiki/Resourcepacks:-Blockmap.json">assets/presencefootsteps/config/blockmap.json</a></td></tr>
<tr><td>Golem/Entity Map</td><td><a href="https://github.com/Sollace/Presence-Footsteps/wiki/Resourcepacks:-Golemmap.json">assets/presencefootsteps/config/golemmap.json</a></td></tr>
<tr><td>Entity Stances</td><td><a href="https://github.com/Sollace/Presence-Footsteps/wiki/Resourcepacks:-Locomotionmap.json">assets/presencefootsteps/config/locomotionmap.json</a></td></tr>
<tr><td>Sound Map</td><td><a href="https://github.com/Sollace/Presence-Footsteps/wiki/Resourcepacks:-Primitives.json">assets/presencefootsteps/config/primitives.json</a></td></tr>
<tr><td>Config Values</td><td>assets/presencefootsteps/config/variator.json</td></tr>
<tr><td>Sounds (vanilla)</td><td>assets/presencefootsteps/config/sounds.json</td></tr>
<tr><td>Sounds (vanilla) - ogg files</td><td>assets/presencefootsteps/config/sounds/...</td></tr>
<tr><td>Mono-Sounds (vanilla)</td><td>assets/presencefootstepsmono/config/sounds.json</td></tr>
<tr><td>Mono-Sounds (vanilla) - ogg files</td><td>assets/presencefootstepsmono/config/sounds/...</td></tr>
</table>

All of the above files are optional, and which ones you include will depend on how complex your additions are intended to be. Most people who want to simply add sounds for a mod's blocks will only be concerned about the `blockmap.json`.

However, if you're a mod author looking to add your own, custom, sounds to Presence Foosteps, you may also be interested in the `sounds.json` and related directories, all of which work identically to vanilla's method for adding sounds (because it is). The only difference from vanilla is that presencefoosteps will switch to using the `mono` variants when playing sounds in certain circumstances.

