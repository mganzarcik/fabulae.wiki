Characters advance through levels by gaining experience, either through combat, by completing quests or by skill use. There are no character classes and characters advance at a rate defined by their race’s experience gain multiplier. Experience gained via combat is based on the group’s level relative to the level of the enemy.

Each level gained, the main stats (HP, MP, SP) of the character increase randomly based on his race. Every level, the character gains two [skill](https://github.com/mganzarcik/fabulae/wiki/Skills) points (configurable) he can allocate to skills, but can never go over base rank 5 (configurable, modifiers not included) in any skill. Every skill can only be increased once per level (configurable).

Every 2 levels (configurable), the character can also choose from a pool of [perks](https://github.com/mganzarcik/fabulae/wiki/Perks), based on the perk requirements. 

# Experience gain

## Experience gain in combat

Every character in the game has a base experience value assigned. This is the amount of experience a player character group would receive for defeating this character if they had equal levels. During combat, every time an enemy is killed his level is compared to the average level of the player character group and then the actual experience gained is calculated:

`actualExperience = baseExperienceValue + (enemyLevel – playerCharacterGroupAverageLevel) * (baseExperienceValue/ enemyLevel)`

Examples:
> **Level 5 bandit with baseExperienceValue = 100 is fighting a level 7 player character group.**
>
> actualExperience = 100 + (5 -7) * (100/5) = 100 - 40 = 60
> 
> **Level 10 dragon with baseExperienceValue = 500 is fighting a level 7 player character group.**
>
> actualExperience = 500 + (10 -7) * (500/10) = 500 + 150 = 650

This actualExperience is then added to the pool of experience gained. It is not immediately awarded to the player. Once combat ends, all experience in the pool is divided by the number of alive characters in the party (rounded down) and the result assigned to each surviving member after being multiplied by that member’s experience gain multiplier.

## Experience gained via quest completion

Each quest has a constant amount of experience assigned. This is not relative to the party’s level. Once the quest is completed, the amount is divided by the number of live characters in the party (rounded down) and the result awarded to each live member after being multiplied by that member’s experience gain multiplier.

## Experience gained via skill use

Following [skills](https://github.com/mganzarcik/fabulae/wiki/Skills) earn experience. Only the user of the skill gains the experience points. The numbers below must always be multiplied by the user’s experience gain multiplier before being awarded.

* [Lock picking](https://github.com/mganzarcik/fabulae/wiki/Skills#lock-picking): lock level * 5
* [Traps](https://github.com/mganzarcik/fabulae/wiki/Skills#traps) (find): trap level * 2
* [Traps](https://github.com/mganzarcik/fabulae/wiki/Skills#traps) (disarm): trap level * 3
* [Hunting](https://github.com/mganzarcik/fabulae/wiki/Skills#hunting) (success only): chance to catch / 10
* [Scouting](https://github.com/mganzarcik/fabulae/wiki/Skills#scouting) (on successfully finding water, or avoiding random encounter): chance to find / 10
* [Persuasion](https://github.com/mganzarcik/fabulae/wiki/Skills#persuasion) (success only): chance to succeed / 5
* [Climbing](https://github.com/mganzarcik/fabulae/wiki/Skills#climbing) and [swimming](https://github.com/mganzarcik/fabulae/wiki/Skills#swimming) (success only): chance to succeed / 10

## Experience table

Experience table is defined globally and it is the same for all races and characters. Characters can still progress at a different pace according to their race, but the table is the same.

The table is defined by defining the required experience gain for every level. This is the amount of new experience the character must gain in order to reach a new level.

Example:

[ExperienceTable.csv](https://github.com/mganzarcik/fabulae-showcase/blob/master/showcase/experienceTable.csv)

`100,150,200,250,300,350,400,450,500,600,700,800,900,1000,1100,1300,1500,1700,1900,2100`

This definition results in the following table:
<table>
<tr>
	<th>Level</th>
	<th>Required experience total</th>
	<th>Required experience gain</th>
	<th>Experience gain difference</th>
</tr>
<tr>
	<td>1</td>
	<td>100</td>
	<td>100</td>
	<td></td>
</tr>
<tr>
	<td>2</td>
	<td>250</td>
	<td>150</td>
	<td>50</td>
</tr>
<tr>
	<td>3</td>
	<td>450</td>
	<td>200</td>
	<td>50</td>
</tr>
<tr>
	<td>4</td>
	<td>700</td>
	<td>250</td>
	<td>50</td>
</tr>
<tr>
	<td>5</td>
	<td>1000</td>
	<td>300</td>
	<td>50</td>
</tr>
<tr>
	<td>6</td>
	<td>1350</td>
	<td>350</td>
	<td>50</td>
</tr>
<tr>
	<td>7</td>
	<td>1750</td>
	<td>400</td>
	<td>50</td>
</tr>
<tr>
	<td>8</td>
	<td>2200</td>
	<td>450</td>
	<td>50</td>
</tr>
<tr>
	<td>9</td>
	<td>2700</td>
	<td>500</td>
	<td>50</td>
</tr>
<tr>
	<td>10</td>
	<td>3300</td>
	<td>600</td>
	<td>100</td>
</tr>
<tr>
	<td>11</td>
	<td>4000</td>
	<td>700</td>
	<td>100</td>
</tr>
<tr>
	<td>12</td>
	<td>4800</td>
	<td>800</td>
	<td>100</td>
</tr>
<tr>
	<td>13</td>
	<td>5700</td>
	<td>900</td>
	<td>100</td>
</tr>
<tr>
	<td>14</td>
	<td>6700</td>
	<td>1000</td>
	<td>100</td>
</tr>
<tr>
	<td>15</td>
	<td>7800</td>
	<td>1100</td>
	<td>100</td>
</tr>
<tr>
	<td>16</td>
	<td>9100</td>
	<td>1300</td>
	<td>200</td>
</tr>
<tr>
	<td>17</td>
	<td>10600</td>
	<td>1500</td>
	<td>200</td>
</tr>
<tr>
	<td>18</td>
	<td>12300</td>
	<td>1700</td>
	<td>200</td>
</tr>
<tr>
	<td>19</td>
	<td>14200</td>
	<td>1900</td>
	<td>200</td>
</tr>
<tr>
	<td>20</td>
	<td>16300</td>
	<td>2100</td>
	<td>200</td>
</tr>
</table>

The experience table also defines the hard level cap which, once reached, prevents characters from gaining more experience. Level cap is the last defined level in the table, in this case level 20.