Any character in the game can enter a stealth mode and start sneaking. Sneaking characters move at sneaking speed, which is different from normal speed and defined by their race.

When stealth becomes activated, view cones of all characters in sight become visible. View cones of hostile characters will be rendered red. Length of the view cones is half of the sight radius, they are 90 degrees wide and always oriented according to the character orientation. 

<img src="https://github.com/mganzarcik/fabulae-documentation/blob/master/sneaking.png" width="750px">

Moving while sneaking during combat costs twice as much as normal.

Enemies will not initiate combat if the PCs stay outside of their view cones and the PCs make a stealth check. The PC must make a new stealth check every time he or she walks over 10 tiles (configurable) inside enemy sight radius (this counter is reset if a character leaves the sight radius and then returns). This means that stationary PCs outside of enemy view cones are not going to be detected at all.

Once the PC enters an enemy view cone, he will be immediately detected unless invisible. Invisible characters will only get detected if the invisibility is dispelled or its duration runs out.

All characters get a 20% bonus (configurable) to their stealth check if in darkness. Darkness is defined as ambient light equal to night light and in no direct light.

Using any object while in the stealth mode and inside enemy radius triggers additional stealth check with penalties depending on the type of action performed (the penalties are configurable):

<table>
<tr>
	<th>Action</th>
	<th>Penalty</th>
</tr>
<tr>
	<td>Pick up item</td>
	<td>0</td>
</tr>
<tr>
	<td>Lock picking</td>
	<td>-15</td>
</tr>
<tr>
	<td>Disarming a trap</td>
	<td>-15</td>
</tr>
<tr>
	<td>Open container</td>
	<td>-30</td>
</tr>
<tr>
	<td>Open / Close door</td>
	<td>-30</td>
</tr>
<tr>
	<td>Cast spell / Use perk</td>
	<td>-30</td>
</tr>
<tr>
	<td>Talk to non hostile NPC</td>
	<td>-45</td>
</tr>
</table>

Failing a trap disarm when sneaking in enemy radius automatically triggers combat.

Attacking when sneaking stops the character from sneaking and starts combat.

Starting a combat for any other reason also stops all player characters from sneaking.