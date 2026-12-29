## EXPLANATION:
A Pixel/falling sand style game inspired by the classic, falling sand game. More specifically WxSand that i spent fun times creating mods for. I want to make those mods into real full games and fully realize them.

It should not be too heavy. There's no crazy graphics involved, only pixels ona  screen. Some may have slight little additions (some pixels may have a shield or sword, or others have armor etc) but mostly just pixels.

You set up scenarios then let it play out automatically, come back hours or days later and see how it turned out like a simulation. Or directly draw into the live battle and manipulate it like a god if you want to.

I want to call it  Pixel Wars


## QUESTION TO YOU:
WxSand launches like a program. Maybe I can do the same for now and if i want to port to steam or other platforms i can do that later. Again its a pixel based game so shouldn't be too crazy.

What do you suggest I do to make this?

## FEATURES + MOD MAKER:

The game starts paused in draw mode, then when ready you hit play everything activates (all the elements and their behaviors)

Drawable landscapes. You start with a black canvas on the left. On the right side of the screen is a panel with elements. You can resize the canvas if you want. In the right panel you have land elements (woods, grass/plains, stone, mountain, sea, river, lava, etc), you have buildings (like walls, gates, castle, watchtower, cannon tower, etc), you can have defenses like barricades, spiked walls, etc, you can have misc elements like bombs, cannonballs, fireballs, etc just random stuff. Then lastly you have your army which can be calvary, swordsman, spearman, cannoneer, archer, etc.

I want to make this editable later but that will be an entirely complex thing in itself. Make your own custom landscapes, troops, buildings, vehicles, behaviors, reactions, custom health, damage, armor, etc. Anything in the right panel can be edited entirely in an editor to effectively make your own game but use the core of Pixel Wars almost like a mini engine (not really an engine obviously, but its a feature that acts like an in game mod maker)

## SAVING:
You can save a screenshot of your battlefield which you can load again and play later. It prompts you "name your battle" and you put it into a selected battlefield folder.

## GAMEPLAY:
Total war - you draw two walled castles with a king inside. Set up the battlefield how you'd like with barricades, ruins, landscape stuff like mountains forests, streams etc. Each army fights trying to break down the walls and kill the king. One the king is killed a nova gets sent out across the battlefield killing anything related to that kingdom such as troops, civilians, and buildings.

## SCALE:
You can make battles small and very close up, or large scale where pixels are, well, pixels. The close up ones you can see the pixels bigger. Potentially even seeing pieces of pixels (pixels are made of smaller pixels in small scale battles, light physics can apply) flying off during fights when clashing with swords and what not. On a bigger scale the pixels "pop" in a bloody mist if killed or some other effect that you can give. Maybe yellow sparks to signify clashing swords meaning no one died from that clash but soldiers made contact.

We can do small scale, medium scale, large scale battles.

## UPGRADES:
Factions will have civilians who become workers by touching a job building. Job buildings only allow a certain amount to work for it known as "Population." Some buildings, all turrets, all walls can be upgraded. Visually they change when upgraded. Usually by color or some decoration. But while it upgrades you can see it actively changing color live from the point of contact the worker upgraded it from until the color (from the upgraded version) fully consumes the old version. 

**Upgrade visual explanation**

Say a wall is wood, and it's brown, but then it upgrades to stone, grey, it looks like the new color, grey is washing over/consuming the old wall/color. This is how it functions in WxSand. When one element turns into another. It isn't instant it happens like a chemical reaction.

Here's how to think about it from WxSand (but it doesn't have to be this way if a cleaner more optimized way exists)

A worker touches a wood wall, worker upgrades wood wall, this makes a new element called "wood-to-stone" and it literally just consumes wood and then leaves stone in its place as it moves along like a wave; so it would be like wood-to-stone touches wood, creates new elements stonedecay then after a few seconds stonedecay turns into the actual stone. And this is the whole upgrade process in WxSand its like an entire reaction. Thats why you can visually see it happening.

**Upgrade Process**

Each building has progress bar and an upgrade goal. Some Require 10 ingots of a certain or, or maybe 5 ingots and 10 wood, or maybe just all stone, or maybe some of each. It depends on the building and tier. Once a building hits it's upgrade goal/threshold it will evolve to the next tier and have some sort of visual indication. Most buildings have 4 tiers and their visual indications are a border color.

**Building Information (on hover)**

Also, when hovering over the building it will show the progress bar, and the resources need indicated by a sprite of the resource and a nubmer showing the remaining amount needed.

When you hover over it it will also display a little text saying "Upgrader 5 (name) is coming" if an upgrader is currently working on upgrading that building.

**Tiers & Visual Indication**
No border is tier 0, Iron (dark grey) is tier 1, Silver (silver) is tier 2, gols (gold) is tier 3, and obsidian (black with gold specs) is tier 4.

Building upgrades will be explained in the building section.

**Setting Priority**

If you manually want to interact with the war simulation you can hover over a job building, click it and it will pop up two buttons - Green for top priority (upgraders will work on upgrading that building immediately if resources are available) and then Red for set to last in the priority queue.

## JOBS/JOB BUILDINGS:
Somewhat explained in UPGRADES above.

Some civilians have jobs like miner, woodcutter, stonemason, blacksmith, guard, organzier, upgrader, and combat builder.

Civilians have a chance to turn into a worker when touching a job building.

The jobs below are for humanoid factions (humans, elves, dwarves). Horde, Undead, and Insectoid get their own unique workers based on their different civilization and society.

**Miner**
- Description: Mines produce multiple ores. You start with stone, then you can get iron, then can get silver, then gold, then obsidian. Mines need to be upgraded to dig dipper and produce rarer ores. 
- Job Building: Mineshaft
- Population: Start 10. +5 per tier.
- Upgrade: YES
- Upgrade Effect: Miners have a small chance to get an ore 1 tier above which is what is often needed to upgrade to that next tier. Once at a higher tier its easier to get the previous tier so for example a silver pickaxe mine gathers iron faster and sometimes rarely, gold, etc.
- Upgrade Tiers: 4
    - 1 = 5 wood 10 iron ingots
    - 2 = 15 wood 10 silver ingots
    - 3 = 30 wood 10 gold ingots
    - 4 = 50 wood 10 obsidian ingots
- Role: Ore is gathered by organizers and given to blacksmiths, blacksmiths produce ingots and then upgraders collect them and drop them off to where they are needed for upgrades.

**Woodcutter** 
- Description: Nothing fancy here just gathers wood. Can have their axes upgraded like miners. Iron to silver to gold, then obsidian. This just determines the gather rate.
- Job Building: Lumber mill
- Population: Starts with 10. +5 per tier.
- Upgrade: YES
- Upgrade Effect: Just determines gather rate. The higher the tier the faster workers gather wood.
- Upgrade Tiers: 4
    - 1 = 5 stone 5 wood 2 iron ingot
    - 2 = 5 stone 10 wood 2 silver ingot
    - 3 = 10 stone 15 wood 3 gold ingot
    - 4 = 20 stone 20 wood 5 obsidian ingot
- Role: Wood is gathered by organizers and put into storehouses until needed for upgrades. Then upgraders collect them and drop them off to where they are needed for upgrades.

**Blacksmith** 

- Description: Just uses ores to produce ingots for metal based upgrades.
- Job Building: Smithy
- Population: 1
- Upgrade: NO
- Upgrade Effect: NO
- Upgrade Tiers: 1
- Role: Produces ingots used for upgrading. Organizers pick up ingots stored at the Smithy upon creation then store them in a store house. Upgarders will then take them and use them for upgrading where needed,
- Mechanic: Ingots produce instantly when given an ore.

**Stonemason**

- Description: They just gather stone.
- Job Building: Quarry
- Population: 10
- Upgrade: NO
- Upgrade Effect: NO 
- Upgrade Tiers: 
- Role: Stone is gathered by organizers and put into storehouses until needed for upgrades. Then upgraders collect them and drop them off to where they are needed for upgrades.

**Organizer** 

- Description: Literally has 1 job which is to go to quarries, mines, and lumber mills and bring the resources back to the storehouse. Sometimes delivers to battlefield storehouses depending on storehouse priority setting.
- Job Building: Storehouse
- Population: 10
- Upgrade: YES
- Upgrade Effect: Storehouses can store +10 more wood and +10 more stone and +5 of every ingot type per tier.
- Upgrade Tiers: 4
    - 5 wood 5 stone 2 iron ingot
    - 5 wood 5 stone 2 iron ingot 2 silver ingot
    - 10 wood 10 stone 2 iron ingot 2 silver ingot 2 gold ingot
    - 10 wood 10 stone 2 iron ingot 2 silver ingot 2 gold ingot 2 obsidian ingot
- Role: Organizes the resources of the kingdom neatly in storehouses so upgraders can then use them to upgrade buildings, walls, defenses, turrets, etc.

**Upgrader**

- Description: Gathers resources from the storehouse and applies them to whatever needs upgrading.
- Job Building: Toolshed
- Population: 5. +2 per tier.
- Upgrade: YES
- Upgrade Effect: Upgraders can carry more resources - +3 resources carried per tier.
- Upgrade Tiers: 4
    - 10 wood 1 iron ingot 1 silver ingot
    - 20 wood 2 iron ingot 2 silver ingot
    - 30 wood 3 iron ingot 3 silver ingot 1 gold ingot
    - 50 wood 5 iron ingot 5 silver ingot 2 gold ingot 1 obsidian ingot
- Role: The worker that keeps the entire kingdom competitive at war. They upgrade job buildings, walls/gates, and turret.

**Combat Builder**

- Description: The only worker that goes out on the battlefield besides organizers to deliver resources. The backbone of how the game progresses. Builds outposts and lays down defenses like barricades, traps, watchtowers, outposts, and other battlefield buildings. Most civilians are reluctant to do this job so its rare for one to produce so it takes a little bit for one to take it.
- Job Building: Gatehouse
- Population: 2
- Upgrade: NO
- Upgrade Effect: NO
- Upgrade Tiers: 1
- Role: Keeps the game going and gets units on the battlefield.

EXTRA MECHANICS:
- they VERY rarely produce a builder hut which produces more combat builders (only 3 per hut).
- they produce 1 battlefield storehouse per builder for a maximum of only 5 total on the field (per faction)
- they produce watch towers that when touched by archers can be manned and fire arrows  in random directions
- they produce barracks which spawn normal soldiers
- they produce archer huts that spawn archers
- they produce stables that spawns calvary
- they produce an elite barrack that spawns elite units
- they produce workshops that spawn catapults and trebuchet
- they can build a hero hall - only a maximum of 1 hero hall per faction is allowed on the battlefield.
- they lay down random barricades and spike traps that kill enemies

SPAWN MECHANICS:
Every time they move they have a chance to spawn any of the above battlefield buildings or defenses. The chance for something to spawn depends on that buildings individual probability.

UPGRADING BUILDINGS:
They can upgrade each building using resources from the battlefield storehouses.

Combat Builders are special. They don't need to transport resources like upgraders do. They magically transfer them. Combat builders passively build things, but when they touch battle buildings or defenses they have a chance to upgrade that building.

If they die with resources those resources go back to the storehouse. If the storehouse is destroyed it goes to the next one. If all are destroyed the resources go to the city storehouse.

(see BUILDING UPGRADE SECTION)

**Guard** - civilian that touches a guard house. Fights off invaders.
Can be upgraded 5 tiers. Using wood, stone and ingots. 

Population: Starts with 10 units and each upgrade adds 10 more available spots.

- Description: Fights off invaders. Soldier for within the walls.
- Job Building: Guard House
- Population: 
- Upgrade: YES
- Upgrade Effect: Higher HP + more damage + armor at tier 4 
- Upgrade Tiers: 4
    - 5 wood 5 iron ingots
    - 10 wood 5 silver ingots
    - 15 wood 5 gold ingots
    - 20 wood 10 iron ingots 10 silver ingots 10 gold ingots 5 obsidian ingots
- Role: Protects the inner city from outside invaders during sieges.
- Mechanic: Has a very small chance when creating new guards at tier 4 to create and "Elite Guard" with a gold border around their pixel and has x2 every stat (HP, damage, armor). Very rare spawn.

## CIVILIAN POPULATION:
Civilians make up cities. Sometimes civilians build houses which then provide more civilians, until they consume an entire piece of land. Civilians are only allowed to roam on a special piece of land and houses are only allowed to be built on it too, to prevent civs moving on to the battlefield outside the city walls. When civilians touch job buildings, like mines, blacksmith, lumbermill, quarry, etc, they have a chance of taking on that job and becoming a worker. Their color changes to reflect that.

Each faction has their own set of colors to represent which unit/pixel is which. Red might be a targaryen factions civilian where white may be a starks civilian color (i made a game of thrones inspired wxsand mod).


## BUILDINGS + BEHAVIOR

Job buildings were mostly covered in the job/job building section.

Buildings often have some mechanic. Meaning they function different than "drawn" buildings such as a castle, castle walls, city walls, etc. The buildings in this section are buildings that are interacted with or do something like spawn things. Often these are just battlefield buildings.

Buildings vary between factions. Humanoid buildings (human, elf, dwarf) are similar in function though some may have different names and some may even have their own unique buildings. Non humanoid (horde, insectoid, undead) often have entirely different mechanics, buildings (including job), and behaviors.

All unit color reflects their building color. Buildings are a pixel surrounded on every side by other pixels. The pixel on the inside is  the "heart" if it is touched it will catch onf ire and be destroyed. The outer "shell" pixels have a 80% chance not to be destroyed for every contact made. Giants, Monstrosities, and heroes always have 100% chance to destroy the outer shell.

It looks like this:

[][][]
[]<3[]
[][][]

The <3 in the center is the "heart"
The [] represents an outer shell pixel

It is actually the outer shell that causes spawns. So think of it as x8 chance (since there's a total of 8 outer shell pixels around the heart) x the % for the unit to spawn.

**HUMANOID JOB BUILDINGS**

**GENERAL**
Hero Hall - Spawns heroes - TBD IN V2

Outpost - Spawns combat builders (Color always matches faction civilian house color)
Battlefield Storehouse - Stores resources for battlefield building upgrades.

## HUMANOID

**Human**

**Barracks**

- Description: Basic soldier for the human armies.
- Color: White
- Type: Battlefield building
- Unit(s): Swordsman + Spearman (has 50% chance to spawn either)
- Upgrade: NO
- Upgrade Effect: NO
- Role: Cannon fodder. Adds massive numbers to the field.
- Spawn Rate: 60% chance to spawn every 2 seconds.
- Combat Builder Build Chance: 35% every 5 seconds

**Elite Barracks**

- Description: Spawns knights in heavy armor.
- Color: Grey
- Type: Battlefield building
- Unit(s): Knights
- Upgrade: NO
- Upgrade Effect: NO
- Role: Turn the tides and hold the line. Human tanks.
- Special mechanic: They have +3 armor. If they touch an elite barrack all their lost armor is restored. All elite barracks have their own Blacksmith. Convenient! They also have a special ability; they have a 10% chance to use every 5 seconds. It's a sweeping crescent strike in front of them. Kills all enemies it touches unless they have armor or they're a giant or monstrosity class enemy. In that case it does 3 HP damage.
- Combat Builder Build Chance: 1% every 5 seconds

**Stables**

- Description: Directional units with soldiers mounted on horseback.
- Color: Light Brown
- Type: Battlefield building
- Unit(s): Calvary
- Upgrade: YES
- Upgrade Effect: Adds armor 
- Upgrade Tiers: 3
    - Light armor = +1 armor -10% spawn rate
    - Medium armor = +2 armor -15% spawn rate
    - Heavy armor = +3 armor -25% spawn rate
- Upgrade Cost By Tier:
    - 1: 15 Iron ingot + 15 wood
    - 2: 10 Silver ingot + 5 gold ingot + 30 wood
    - 3: 5 Obsidian ingot + 5 silver/gold ingot
- Role: Push back enemies and break lines causing openings.
- Spawn Rate: 30% chance every 2 seconds
- Special mechanic: Charge - Units will occasionally (10% chance) charge towards enemies in a straight line and continue for 1 seconds in that direction every 5 seconds.
- Combat Builder Build Chance: 15% every 5 seconds

**Archer Hut**

- Description: Soldiers who shoot arrows directionally.
- Color: Light Green
- Type: Battlefield building
- Unit(s): Archers
- Upgrade: NO
- Upgrade Effect: NO
- Role: Kill enemies from a safe distance giving the front lines relief.
- Spawn Rate: 45% chance every 2 seconds.
- Combat Builder Build Chance: 25% chance every 5 seconds.
- Fire Rate: 30% chance every 3 seconds
- Special Mechanic: Archers shoot arrows toward enemy direction. Arrows despawn after 1 second meaning it missed if it doesn't hit a target.

**Workshop**

- Description: A unit meant to shake the battlefield, knock down enemy walls, and turn the tides of war.
- Color: Brown
- Type: Battlefield building
- Unit(s): Catapult
- Upgrade: YES
- Upgrade Effect: Makes projectiles leave a area of fire for 2 seconds.
- Upgrade Tiers: 1
    - Add fire explosion property to projectile
- Upgrade Cost By Tier:
    - 1: 15 Iron ingot + 30 wood + 30 stone
- Role: Blast holes in enemy lines and destroy enemy buildings
- Spawn Rate: 3% chance every 2 seconds
- Combat Builder Build Chance: 5% every 5 seconds
- Special Mechanic: Catapults shoot arrows toward enemy direction. They target enemy buildings. Projectiles can "fly" in the air for 3 seconds. When the 3 seconds is up it causes a small explosion at the impact site killing all enemies and destroying all enemy buildings in that radius.
- Fire Rate: 10% chance every 3 seconds

**Elf**

**Elven Barracks**

- Description: Basic soldier for the elven armies.
- Color: Green
- Type: Battlefield building
- Unit(s): Swordsman + Spearman (has 50% chance to spawn either)
- Upgrade: NO
- Upgrade Effect: NO
- Role: Cannon fodder. Adds massive numbers to the field.
- Spawn Rate: 60% chance to spawn every 2 seconds.
- Combat Builder Build Chance: 35% every 5 seconds

**Druid Hall**

- Description: A unique unit that summons animals to fight for it. Doesn't attack, only summons.
- Color: Dark Green
- Type: Battlefield Building
- Unit(s): Druid
- Upgrade: NO
- Upgrade Effect: NO
- Summons: 
    - Tiger - 15% chance per 5 seconds
    - Bear - 10% chance per 5 seconds +1 armor
    - Elephant Stampede - 1% chance per 5 seconds - spawns 10 Elephants that run in the direction of the enemy. +1 armor per elephant. They despawn after 2 seconds. Destroys buildings on touch.
    - Giant Eagle - 0.5% chance every 5 seconds - crashes down on the ground at random up to 5 times killing all enemy units in the radius. After the 5 attacks it ends with destroying an enemy building then despawns.
- Role: Turn the tides of battle at random in a big way.
- Spawn Rate: 10% chance every 2 seconds.
- Combat Builder Build Chance: 1% every 5 seconds

**Elite Archer Hut**

- Description: A feared enemy skilled in both melee glaives and archery
- Color: Purple
- Type: Battlefield Building
- Unit(s): Glaive Archer
- Upgrade: YES
- Upgrade Effect: Armor and a 2 skills
- Upgrade Tiers: 4
    - Penetrating Shot: Normal arrows can now penetrate through an enemy and kill an extra one.
    - +1 Armor
    - Glaive Counter: Has a 50% chance to kill an enemy instead that would've killed the Glaive Archer.
    - Multishot: Archer shoots 3 directional arrows at enemies. Has a 10% chance to cast every 5 seconds. -10% fire rate.
- Upgrade Cost By Tier:
    - 1: 15 Iron ingot + 1 silver ingot
    - 2: 10 Silver ingot + 3 gold ingot
    - 3: 10 Gold ingot + 1 obsidian ingot
    - 4: 3 Obsidian ingot + 5 iron/gold/silver ingot + 30 wood
- Role: Provide significant ranged advantage; especially when upgraded.
- Spawn Rate: 5% every 2 seconds.
- Combat Builder Build Chance: 3% chance every 5 seconds.
- Fire Rate: 25% chance every 3 seconds

**Glaive Workshop**

- Description: War machines that shoot massive glaives into enemy lines. Not build for taking down enemy buildings but instead built to cleave down enemy soldiers in big amounts.
- Color: Burgundy
- Type: Battlefield Building
- Unit(s): Glaive Thrower
- Upgrade: YES
- Upgrade Effect: Increases % to shoot
- Upgrade Tiers: 1
    - Increases chance to shoot by 10%
- Upgrade Cost By Tier:
    - 1: 3 Obsidian ingot + 30 wood
- Role: Decimate enemy lines.
- Spawn Rate: 10% chance every 3 seconds
- Combat Builder Build Chance: 3% chance every 5 seconds
- Fire Rate: 10% chance every 3 seconds

**Special: Ent Grove**

- Description: A giant walking pissed off sentient tree.
- Color: Neon Green
- Type: Battlefield Building
- Unit Type: Giant
- Health Points: 10
- Unit(s): Ent
- Upgrade: YES
- Upgrade Effect: Armor/HP + a skill 
- Upgrade Tiers: 4
    - +1 Armor
    - +5 HP
    - +1 Armor
    - Natures Wrath: An explosion that kills all initial enemies in its radius. Spreads green roots within that radius that enemies have to chop through. Elves can move freely on it. Despawns in 10 seconds. Acts like temporary area denial. Has a 5% chance to cast every 5 seconds.
- Upgrade Cost By Tier:
    - 1: 30 Wood + 5 iron ingot
    - 2: 50 Wood + 5 silver ingot
    - 3: 50 Wood + 5 silver/gold ingot
    - 4: 100 Wood + 2 obsidian ingot
- Role: Destroy enemies without mercy and be the tank AND cannon of the elven army.
- Spawn Rate: 0.5% chance every 3 seconds.
- Combat Builder Build Chance: 0.5% chance every 5 seconds.
- Combat Mechanic: 
    - Stomp: Occasionally smashes the ground for a small radius around the Ent and kills all enemies nearby. 10% chance every 5 seconds.
    - Throw: Throws a boulder at enemies or enemy buildings. Has radius similar to a catapult. 5% chance every 5 seconds
    - Tree Swipe: Uses a tree and swipes a crescent in front of the Ent killing all soldiers. 5% chance every 5 seconds

**Dwarf**

**Dwarven Barracks**

- Description: Basic axe wielding soldier/berserker for the dwarven armies.
- Color: Beige
- Type: Battlefield building
- Unit(s): Axeman or Berserker (95% axeman 5% berserker)
- Upgrade: YES
- Upgrade Effect: Unlocks berserker
- Upgrade tiers: 1
    - Unlocks berserker spawn
- Upgrade Cost By Tier:
    - 1: 5 Iron/silver ingots
- Role: Cannon fodder. Adds massive numbers to the field.
- Spawn Rate: 60% chance to spawn every 2 seconds.
- Combat Builder Build Chance: 35% every 5 seconds
- Special mechanic: Berserkers will only die once they kill 2 enemies with a 50% chance of living on the 2nd kill and can kill a 3rd final enemy before truly dying.

**Dwarven Hammer Hall**

- Description: The dwarves elite units
- Color: Light Brown
- Type: Battlefield building
- Unit(s): Hammerguard
- Upgrade: YES
- Upgrade Effect: Adds a radius ability and throw ability + armor 
- Upgrade Tiers: 4
    - +1 Armor
    - Hammer Throw: Throws hammer ahead killing a singular target. Des pawns after 1 second if no hits. 50% chance every 5 seconds.
    - +1 Armor
    - Hammer Smash: Smashed the ground for a small radius around the Hammerguard, and sends out "shockwave" projectiles in 5 directions around the Hammerguard. Projectiles last 1 second before despawn if no contact is made. Has a 5% every 5 seconds to cast.
- Upgrade Cost By Tier:
    - 1: 5 Iron ingots
    - 2: 2 Obsidian ingots
    - 3: 10 Iron ingots
    - 4: 5 Obsidian ingots
- Role: Smashes foes down clearing the way for their berserker brothers. 
- Spawn Rate: 5% every 2 seconds.
- Combat Builder Build Chance: 3% chance every 5 seconds.

**Musket Hut**

- Description: Angry dwarves with muskets that shoot directional bullets
- Color: Chestnut
- Type: Battlefield building
- Unit(s): Dwarf Blaster
- Upgrade: YES
- Upgrade Effect: Increases kill count + special effects
- Upgrade Tiers: 4
    - Iron Bullet: Kill 2 targets total. Normal fire rate.
    - Silver Bullet: Kill 2 targets total. Normal fire rate. Does extra damage to the undead (kills 3 targets total for undead targets).
    - Gold Bullet: Kill 3 targets total. Normal fire rate. Same as silver bullet for killing undead except it kills 4 targets.
    - Obsidian Bullet: Kill 3 targets total. Normal fire rate. Kills 5 undead total. The bane of giants and monsters 
    does 5 HP damage.
- Upgrade Cost By Tier:
    - 1: 10 Iron ingots
    - 2: 10 Silver ingots
    - 3: 10 Gold ingots
    - 4: 10 Obsidian ingots
- Role: Blast enemies out of existence
- Spawn Rate: 5% every 2 seconds.
- Combat Builder Build Chance: 25% chance every 5 seconds.
- Fire Rate: 10% chance every 3 seconds

**Hog Rider Stable**

- Description: Dwarves riding armored hogs into battle.
- Color: Blue
- Type: Battlefield Building
- Unit(s): Dwarf Hog Rider
- Upgrade: YES
- Upgrade Effect: Armor + 1 ability 
- Upgrade Tiers: 2
    - +1 Armor
    - Angry Hog: Hog charge ability chance increased by 15%
- Upgrade Cost By Tier:
    - 1: 10 Iron ingots
    - 2: 2 Obsidian ingots
- Role: Punch holes in enemy lines
- Mechanic: Directional chargers. 5% to charge toward the enemy in a straight line for 1 second every 5 seconds.
- Spawn Rate: 30% chance every 2 seconds
- Combat Builder Build Chance: 15% chance every 5 seconds

**Cannon Workshop**

- Description: Dwarves look big explosions so naturally they love cannons that blow up their enemies
- Color: Orange
- Type: Battlefield Building
- Unit(s): Dwarven (Mega) Cannon  
- Upgrade: YES
- Upgrade Effect: Unlocks Mega Cannon spawn chance
- Upgrade Tiers: 1
    - 0.5% chance to spawn a Mega Cannon instead of a normal Cannon. (Mega cannons explosions have x2 the radius and duration/distance of normal cannons).
- Upgrade Cost By Tier:
    - 1: 10 iron ingots + 5 silver/gold ingots + 2 obsidian ingots + 20 wood
- Role: Blast holes into enemy lines, buildings, and walls.
- Spawn Rate: 5% every 2 seconds
- Fire Rate: 10% every 3 seconds
- Combat Builder Build Chance: 5% every 5 seconds.

**Special: Golem Lab**

- Description: Dwarves are no talented with stone that they can make it come alive as stone guardians!
- Color: Yellow
- Type: Battlefield Building
- Unit(s): [Type] Golem
- Upgrade: YES
- Upgrade Effect: Unlocks chance at different Golem type spawns (default is stone)
- Upgrade Tiers: 4
    - (default) Stone Golem: +1 armor (light grey)
    - Iron Golem +2 armor. 5% every 5 seconds. (grey)
    - Precious Golem: +2 armor. Directional charge for 1s 5% chance every 3 seconds (changes between white and yellow) 3% every 5 seconds
    - Obsidian Golem: Has +3 armor. Directional charge for 1s 10% chance every 3 seconds (yellow) 1% every 5 seconds
    - Behemoth Golem: Giant class. 10 HP. +5 armor. Stomp radius ability 10% every 5 seconds. (red) 0.2% every 5 seconds
- Upgrade Cost By Tier:
    - 1: 10 Iron ingots
    - 2: 10 Silver ingots + 5 gold ingots
    - 3: 10 Gold ingots + 5 obsidian ingots
    - 4: 10 Obsidian ingots
- Role: This is the dwarves major advantage on the battlefield that no other faction can mimic.
- Spawn Rate: 10% for default. Other golems have their own spawn mentioned above.
- Combat Builder Build Chance: 1% chance every 5 seconds

**NON-HUMANOID**

<!-- 
Horde - TBD in V2

Insectoid - TBD in V2

Undead - TBD in V2
-->

**NON-HUMANOID JOB BUILDINGS**

<!-- - TBD in V2 -->

## WALLS

Walls keep invaders out.

Walls can be upgraded by upgraders. There are 3 tiers.

Dwarves typically don't use walls since they burrow deep into mountains. Their gates are typically more fortified and stronger than any other gate though.

Non-humanoid enemies have their own unique kingdoms and combat styles. Especially the undead and insectoids. The Horde use walls but they cant be upgraded and they are mainly just loaded with spikes to kill invaders. Their walls are in small sections that have have "thorn HP" meaning if a wall segment has 20 thorn HP then that wall kills 10 enemies who touch it then the wall breaks. The Horde doesn't expect anyone to reach their city. They prioritize a massive offense over defense.

Enemy siege weapons, giants, or monstrosities are used to break down walls/holes into them. They literally chip away at them by bits and pieces chunks by chunks. Siege projectiles explode on contact when touching a wall and giants/monstrosities do the same but they get to hit the wall 3 times before dying. 

The one special exception is the undead.When a ghoul touches a wall it stays on the wall. When more ghouls join that ghoul they become bigger and bigger until they eventually "climb over" the wall. It is meant to be that the undead pile on one another until they are able to just simply climb over. While in this "biomass" state they are vulnerable to fire. So if any fire touches the biomass the entire mob will burn, but this will deteriorate the wall more and more that it happens.

**Gates**

This also applies to gates as well. Same functionality. The only difference is that gates have a static HP and once it reaches 0 it burns/collapses. Gates haver more HP per tier upgrade. They also respawn in 1 minute from upgraders if you have the right resources. Walls do not rebuild.


## SIEGES

Sieges are when walls are breached, but more specifically when enemy units reach inside city walls.

All enemies no matter the unit type turn into and "invader" so if its human it would be "human invader" if it was an elf "elf invader" etc.

Invaders have the same stats across the board across all factions. They die on contact with defenders/guards and do 1 point of damage to any structures or units.

Invaders 1 shot and destroy homes (homes spawn civilians) but job buildings are unaffected. If all workers are killed then the job building is useless. But they can never be destroyed.

Lastly, to give invaders a slight advantage because only 1 or 2 usually get in at a time, when they enter the city and become an invader, 2 invaders spawn from 1 unit.

## DRAWABLE LANDSCAPES

Landscapes are drawn on to the canvas. You are sculpting the battlefield while paused before you unleash it.

There are 2 brushes.
- Solid
- Speckle

Solid is just what it sounds like. Speckle polkadots whatever you have selected. Rock for example would be speckled on to the battlefield if you  used this with rock.

You can set your brush size/radius and this is shown with an outline.

You can also do point to point. So you select one point and then another and it creates a line of whatever landscape element you have selected between teh two points.

And lastly you can fill. When you click a landscape with a different landscape selected with fill toggled on then that entire landscape (even battlefield) turns into your selected landscape.

**Mouse Hover Feature**

Another important feature is whenever you hover your mouse over anything; a unit, landscape, etc it will tell you and display teh name of what your mouse is hovering over in he bottom right corner.

**Battlefield / Canvas**
Color: Black
Role: The blank canvas is literally the battlefield itself. Anything you don't draw a landscape on and is black is where battles will take place between units and where battlefield buildings will populate.
Mechanic: The area where the wars are fought.

**Land**
Color: Light Green
Role: Serves as areas small fortresses or bases can be built to give armies a foothold on the battlefield.
Mechanic: When a unit touches this it turns into a civilian. Land is a unique landscape because it's the only one that can be colonized. Just like city grounds, the civilian can build houses to produce more civilians. This act6s as a small makeshift city/fortress. The outer rim/edge becomes that faction version of barracks.

The idea is for these to provide a huge boost and edge to whatever faction captures it and becomes a strategic advantage. And of course being the whole perimeter spawns units, these "fortresses" pump up A LOT of units.

**Forest**
Color: Green
Role: Provides wood and accelerates building growth until resources are depleted.
Mechanic: 
- Slows units that enter. 
- Combat Builders that touch it have a 10% higher chance to produce any building they can produce. 
- If they don't they have a 70% chance to turn a pixel of the forest into 1 wod resource which goes back to the battlefield storage house if there is one. If not it goes to the city storage house. 
- The other 20% chance is nothing happens.

**Dense Forest**
Color: Dark Green
Role: Gives elves an advantage.
Mechanic: Dramatically slows anyone who isn't an elf. Elves move normally. Those who are not elves have a 10% chance to go missing (die) every move. Giants and monstrosities don't die and have a 5% on contact to remove a pixel/destroy a part of the forest.

**Rocky Terrain**
Color: Grey w/ Dark Grey Chunks
Role: Slows units that enter except for dwarves.
Mechanic: Slows units that enter except for dwarves. Has a 10% chance every move to break any war machine that enters.

**Bridge**
Color: Dark Brown
Role: Lets units and war machines cross water.
Mechanic: What the role says.

**River**
Color: Blue
Role: Slows units during and 5 seconds after they exit the water.
Mechanic: Slows units. Units have a 5% chance to drown/die every move. Vehicles/war machines can't pass. Giants and monstrosities are immune to slow and death chance.

**Stream**
Color: Light blue
Role: Vehicles/war machines can't pass. 
Mechanic: Combat Builder chance to make any building increases by 5% in radius of streams. Soldiers love an easy water supply to refresh.

**Ocean**
Color: Baby Blue + sparkles white pixels randomly to simulate gleam from the sun
Role: For large scale/naval maps.
Mechanic: Naval battles and invasion simulations to separate lands.

(Warships and naval battle mechanics will be fleshed out later in V2)

**Ice**
Color: Icy White Blue
Role: Changes the rules of the battlefield.
Mechanic: 
- Freezes water into ice if it touches it.
- All units on ice no matter what they are (unless giants or monstrosities) all become 1 hit. All armor is reduced to 0 and when units collide there's a 50% chance that one or the other dies at random. Good footing is important!

**Rock**
Color: Brown
Role: Obstacle
Mechanic: 
- Used to create blocks, choke points, or just general obstructions.
- Can contain ores that when touched by a unit automatically transfer to that factions battlefield storage house or city storage house.
- Can be broken and chipped at by explosives or vehicle/giant/monster projectiles (on contact).
- All Dwarven units can directly chisel at rock and burrow in. They have a 5% chance on contact to mine rock.

**Mountain**
Color: Dark Brown
Role: Obstacle
Mechanic: 
- Functions just like rock
- Contains more ores than rock
- Dwarves make their cities and live in mountains
- When Dwarven city grounds touch mountain a barrier is created to separate the two. That barrier is strong as obsidian.

**Ruins**
Color: Light Grey
Role: Random battlefield obstacle
Mechanic: No mechanic. Just exists to make the battlefield interesting.

**Lava**
Color: Glows red, yellow, and orange. Transitions between colors randomly.
Role: Look cool and spice uyp the battlefield.
Mechanic: Has a 5% chance to kill any unit on contact (they tripped and fell in) 

**Sand**
Color: Yellow
Role: For beaches and what not
Mechanic: Unit are only slightly slower. War machines are slow.

Ocean and Lava animations: How i did it in WxSand was i made the element ocean randomly turn into "sun gleam" which was white, and when sun gleam touched ocean (which it would for sure) then eventually it would turn back into ocean again. I made the reaction to sun gleam a lower chance and the chance to turn back into ocean faster.

Same for lava, yellow would be lava1, red was lava2 and orange was lava3 and i made it where one would have a chance into the other 2, and did that for al of them so the color shifted constantly at random.

Not saying we need to do it this way, especially if there's a better way, but it's one way i did it in WxSand. It was actually the only way i could.

## DRAWABLE BUILDINGS (HUMANOIDS)

**City Grounds**
Color: White (faction color takes over when civilians build their houses on top)
Role: Where civilians, workers and guards roam around.
Mechanic: This is the foundation of any city.

**City Gate**
Color: Brown
Role:  Keep enemies outside
Mechanic: 
- Converts civilians at random into Combat Builders.
- Starts with 10 HP and each upgrade gives 15 more HP. 
- If it's a Dwarf gate it starts at 20 Hp and gets 25 per tier.
- Can be upgraded 6 tiers. Starts at wood.
    - 1: Reinforced Wood (Dark Brown) + (30 wood + 10 iron ingots)
    - 2: Stone (Grey) + (30 wood +  30 stone + 15 iron ingots)
    - 3: Iron (Dark Grey) + (50 wood + 20 iron ingots)
    - 4: Silver (White) + (50 wood + 10 iron ingots + 10 silver ingots) 
    - 5: Gold (Gold) + (50 wood + 10 silver ingots + 10 gold ingots)
    - 6: Obsidian (Black with gold specs) + (100 wood + 50 stone + 5 iron/silver/gold ingots + 10 obsidian ingots)

**City Walls**
Color: Brown
Role:  Keep enemies outside
Mechanic: 
- Turrets can be built on top of the ramparts and also be armed with archers.
- Can be upgraded 6 tiers. Starts at wood.
    - 1: Reinforced Wood (Dark Brown) + (30 wood + 10 iron ingots)
    - 2: Stone (Grey) + (30 wood +  30 stone + 15 iron ingots)
    - 3: Iron (Dark Grey) + (50 wood + 20 iron ingots)
    - 4: Silver (White) + (50 wood + 10 iron ingots + 10 silver ingots) 
    - 5: Gold (Gold) + (50 wood + 10 silver ingots + 10 gold ingots)
    - 6: Obsidian (Black with gold specs) + (100 wood + 50 stone + 5 iron/silver/gold ingots + 10 obsidian ingots)

**Castle**
Color: Grey
Role: Keep the king save inside.
Mechanic: No mechanic, just castle walls.

**Castle Gate**
Color: Brown
Role: Keep invaders outside
Mechanic: 
- Has 50 HP (invaders do 1 damage per contact)

**Throne Room**
Color: Dark Red 
Role: Where the kind/leader resides
Mechanic: 
- Guard spawn rate is increased in this area by 20%
- 4 Guard Houses that spawn guards randomly spawn inside the throne room (generally tries for the edges or corners)

**King/Leader**
Color: Depends on faction 
Role: Acts as the king/leaders defensive layer.
Mechanic: 
- When an enemy touches the king/leader element it has a 10% chance to chip away. This simulates the armor/skin.
- If the enemy reaches the "Heart" within and comes into contact with it, it has a 100% chance to kill the king causing the element to combust and to send a "death shockwave" out that consumes the whole battlefield but only killing units and buildings of that faction. City walls and what not stay untouched and are left like ruins of a defeated kingdom.
- Arrows have a 20% chance to chip away and last up to 3 pixels of damage. That means it has 20% chance per every pixel out of 3. The arrow will despawn on the 3rd pixel killed.

**Heart**
Color: Red
Role: Self explanatory
Mechanic: Explained above in "King/leader"

## HERO:

TBD in V2


## HERO CUSTOMIZATION + RPG/ARMOR/WEAPON UPGRADES

TBD in V2

## COMBAT & MOVEMENT

Combat happens on a contact basis. When two units connect they attack each other. It's 50/50 on which unit dies at random. Different factors play a role like armor and what not. If they hae armor and lose the 50/50 they will lose 1 armor instead of their life.

Parry chance is 10% which means neither die. Sparks of yellow visually flash to show a parry happened.

If a projectile like an arrow hits a target it has a 90% chance of killing the target. 10% the target survives.
If an armored target gets hit with an arrow there's a 10% chance armor is ignored and the target dies.
If a giant or monstrosity is hit there's a 5% chance it's a "critical hit" and does 3 damage instead of 1.
Arrows are always directionally fired towards enemies.

Explosive radius based projectiles only ever kill enemies. They never friendly fire. They are always fired directionally towards enemies.

**Movement**

Movement is sporadic and randomized. A unit always bounces around adjacent "tiles/pixels" next to them at random every millisecond. Unless they have a directional mechanic.

## FACTIONS:

Each faction is different and has unique troops that distinguish them. They also have one significant strength that makes them stand apart.

Also in the side panel you can select which factions to add ti the battle and also assign them a team number. For example if elves and humans are team 1 then they cant harm each other but hurt any other team that isn't 1 similar to an RTS. You also click the factions name to open up their element panel and click it again to minimize it.

**Humans**

House/Civilian color: White

Versatile and highly organized. Humans build vast kingdoms with fortified cities and disciplined armies. Their forces rely on balanced warfare—armored knights, skilled swordsmen, disciplined archers, and powerful siege weapons like catapults. With strong cavalry charges and coordinated battlefield tactics, human armies adapt quickly and overwhelm enemies through strategy, numbers, and steel.

 - Subfaction = Targs - TBD IN V2 (FOR NOW HUMANS ARE GENERIC)
 - Subfaction = Northern - TBD IN V2 (FOR NOW HUMANS ARE GENERIC)

**Targs** - TBD IN V2

Special weapon:

**Northern** - TBD IN V2

Special weapon:

**Elves**

House/Civilian color: Lime Green

Agile and deeply connected to nature. Lives within vast forests and ancient groves that are difficult for enemies to navigate. Masters of ranged warfare with elite archers and glaive warriors who strike quickly and precisely. Druids call upon the power of the wild, summoning powerful Ents and beasts to fight alongside them, while their forces move swiftly through the forest with deadly coordination.

Special weapon: TBD IN V2

**Dwarves** 

House/Civilian color: Light Brown

Strong and can take a beating. Lives in stone or the mountains. Hard to penetrate their kingdom or bases. Produces Golems of various sizes. Small, giant, and behemoth. They also have a strong calvary and produce multi-shot cannons that pepper armies with cannonballs.

Special weapon: ADDED IN V2

Mega turret. They rarely produce BFC (big fucking cannon) that can blast a huge chunk out of a wall if it hits. Otherwise the cannonball has a life bar and each life it kills consumes 1 life until done. BFC is rare to be made and needs certain conditions to be made and the cannonball requires resources so is rarely fired. It is directional and stationary like a huge turret. 3 can eb active on the field at a time.

**Horde** 

TBD in V2

A collection of Orcs, Trolls, Ogres and Goblins. Orcs are a strong unit that can take on many normal soldiers. Some orcs are frenzied which means they roam and can take one more than the average orc typically, the other normal orc is directional. Trolls are great directional archers. Ogres are mindless brutes that smash through buildings and take on many units but are rare to be produced so only few in numbers often exist on the battlefield. Goblins produce at a rapid pace and when they kill a soldier they have a chance to scavenge a resource  (wood, stone, ingot) and run it back to a battlefield storehouse.

Special weapon:

**Insectoid** 

TBD in V2

Breeds rapidly with disposable units. Overwhelms the enemies with numbers. Many weak grunt type enemies with a few heavy armored enemies. They can have directional attacks and climb walls. They form "Swarms" which is a form of building that their grunts add to. Once a certain nubmer of grunts hits the threshhopld the swarm is unleashed in a massive directional devastating attack. Weak alone but strong in clustered numbers.

Special weapon:

**Undead** 

TBD in V2

Spreads rapidly with disposable units. Overwhelms the enemies with numbers. Revives dead enemies to join their ranks. Spreads like a plague. Able to use mostly all units in the game but as a zombified version. However they roam aimlessly relying on luck to clash their targets.

Special weapon:

## MAGIC AND SPELLS:

There are 3 schools of magic with their own range of spells

1. Elemental
2. Manipulation
3. Unholy

**Destruction**

Elemental magic is all about destroying things and causing chaos on the battlefield or fortifying and healing your army.

1. Fire
Description = Throws a destructive fireball or douses an area in fire

Left click = Click, drag, and release to throw a fireball which explode on impact leaving scattered fire behind for a few seconds.

Right click = Click and hold to douse an area in fire which stays behind for 1-2 seconds.

Super = The longer you hold the longer the wall and distance it can travel. It is a directional wall of fire. Indicated with an arrow the direction you want to send it. Consumes and destroys anything in its path except walls but can do exceptional damage to wooden gates and walls. For each second you hold is how long it lasts traveling across the battlefield. For each second you hold is how long it lasts traveling across the battlefield.
(Click and hold then move the mouse in the direction you want to send it)

2. Water
Description = Can be used for destructive or good purposes

Left click = Click and hold to pour water. Can be used to put fires out, counter fire spell or water forests causing them to grow outward. If you water them a lot it turns into dense forest.

Right click = Ice. Click and hold. Temporarily freeze water terrain for 1 minute. Can also be used to freeze enemy units.

Super = Creates a directional wall of water. The long you hold the bigger the wall and thickness of it. Pushes units back and destroys buildings. If you hold for 10 seconds or more it becomes a tsunami and 1 shots any unit and building in its path. For each second you hold is how long it lasts traveling across the battlefield. Does no damage to gates and walls though.
(Click and hold then move the mouse in the direction you want to send it)

3. Wind
Description = Blast units and buildings with destructive wind gusts

Left click = A directional gust that you "place" and that blows enemies back for 3 seconds

Right click = Click and hold to blow enemies off their feet in all directions

Super = Summon a tornado. The power and duration of it depends on how long you hold both buttons. Duration is 1:1 and lasts for as long as you hold the buttons. It is semi-directional as you can nudge it in a direction but it randomly goes where it wants slowly in that direction. Buildings are immediately destroyed and units have a 50% chance of dying when touched.

4. Lightning
Description = The power to electrocute enemies and conjure storms

Left click = Click, drag, release. Throw lighting bolts that explode into burst of lightning on impact killing all it touches.

Right click = Drag and hold. Electrocute enemies

Super = Conjure a hurricane. Last as long as you hold it for. Similar to tornado it is directional but moves slowly and randomly in that direction. Randomly blows enemies back the direction it was sent and also summons random lightning strikes that works the same as the left click.

5. Stone
Description = Make stone, dig earth, or throw boulders!

Left click = Click and hold. Make stone fortifications that stops enemies and fortifies a position. Heals stone made structures.

Right click = Click and hold. Makes a unique terrain, ditch. Dig ditches, moats, etc. Can be filled with water, lava, or filled back in with left click. Lava is made by casting fire right click on ditches and holding for 3 or more seconds. The whole ditch will gradually fill slowly over time. Units move fine in an empty ditch but vehicles/war machines suffer a -50% movement debuff.

Super = Conjure up a boulder. Let go of left click and hold right to drag and release in a direction to roll it across terrain to smash enemy lines, fortifications, buildings, etc. Does good damage to walls and gates. Let go of right click and hold left and drag and release to throw the boulder in a direction. Leaves a moderate sized crater destroying wherever it lands. If it hits a wall or gate does significant damage.

6. Tremor
Description = Shake the earth and cause absolute chaos

Left click = Click drag and release. Sends a directional tremor that travels a small distance of 1-2 seconds. Destroys buildings and fortifications.

Right click = Click drag and release. Directionally splits the earth swallowing any unit even friendly that touches it. Destroys buildings and fortifications. Last for 2 seconds before slowly dissolving/closing.

Super = Cause a massive earthquake. Send a directional earthquake that shoots tremors off in random directions and similarly randomly splits the earth open all over. Devastating for enemy infrastructure. Does massive damage to walls and gates if it hits.

7. Meteor
Description = Send death and chaos from above

Left click = Launches a big meteor at the point of the click. Can also click drag and release and throw a "target" which a meteor will come down and crash in that spot. Meteor impacts work like boulders. They leave a crater and kill all in the impact site. They also act like wind where it gusts all units away and also leaves fire behind in the crater for 3 seconds before going out. Meteor shave a cooldown effect where the more you cast back to back the cost multiplies x2. It resets back to normal after 30 seconds of not casting.

Right click = Similar to left click except it does a meteor shower of 5 very small meteors. Still leaves an impact but is less dramatic and is like a "shotgun blast" version.

Super = The ultimate natural disaster. This requires significant mana and can kill your own army if not careful. Summon a borderline apocalyptic massive meteor that obliterates a major portion of the battlefield. The impact kills everything at ground zero and nearby within a radius. There's a radius outside that radius that causes wind gusts that send units flying backwards with a 50% chance to die. Followed by that, on impact, a wall of fire similar to the fire super attack in all directions around the impact. Wall of fire lasts 3-5 seconds. Walls and gates are instantly destroyed no matter the level if in the impact radius. They are severely damage if within the wind blast radius. It is directional but moves very slowly in the direction you suggested. It can land far into the suggested direction or barely move at all. That's the risk. Better make sure you drag and release hard. Comes in very slowly. You can push it using the wind spell. Additionally has a 50% to trigger an earthquake in any direction of the impact that lasts 5-10 seconds. Fires left behind last up to 30 seconds and random lava pools in the crater last up to 1 minute before dissolving.

8. Regrowth
Description = The power of creation and healing

Left click = Click and hold. Conjure forests. Cast on existing forests to have a 5% chance to spawn a permanent friendly Ent.

Right click = Click and hold. Heal units that have health bars. Heals wooden made structures.

Super = Click and hold. Resurrects a small random portion of deaths from your army at the site of where you clicked. Hold down to increase the radius and the number of soldiers. A randomly selection of unit types is picked and cannot be determined. Click hold and drag to create a wall of thorns that kills enemy units on impact. Death chance varies on enemy unit type. Giants and fire destroy thorns easy and fire catches on it.

9. Cosmic
Description = Cosmic death suited for a god

Left click = Scorch. Click and drag. Doesn't directly hurt units but scorches the land leaving fire behind that lasts for 3-5 seconds. If held in one spot it melts rock and creates a pool of lava in the spot for 30 seconds. This can also be used to boil rivers and streams and create a passing in that spot.

Right click = Click and drag a sun beam that kill anything it touches like ants under a magnifying glass!

Super = Judgement. Consumes max mana. One click anywhere, doesn't matter. Obliterates the entire battlefield causing a complete borderline reset. A massive sun beam penetrates deep into the earth in the center of the battlefield sending waves of fire both left and right across the entire map. These waves of fire are not like the fire super, this one leaves behind random lava pools and piles of fire that last up to 2 minutes. A barren hellish landscape is left in its wake. Additionally, earthquakes travel with the waves of fire. Survival is almost not guaranteed but civilization can make a come back if lucky.

10. Elemental Buff
Description = Opens an elemental wheel on left click. Each element provides a unique buff to units

Left click = Open element selection wheel

Right click = Cast the spell in selected radius. Either click once or hold and move.

Super = None. No Right and left click functionality.

- Fire Buff = Increase damage done (kills the next 3 equal or less powerful units instantly)
- Water Buff = Clashes push enemies very far away instead of a little. Lasts 10 seconds.
- Earth Buff = Gives stone armor. Whenever a unit would've died it instead sheds the armor and lives. Lasts 10 seconds.
- Wind Buff = Increase fire rate of all war machines and archers. Lasts 10 seconds.
- Lightning Buff = Increase movement speed and when unit kills an enemy it has a 5% chance to kill an additional enemy nearby. Lasts 10 seconds.
- Life Buff = When a unit dies it resurrects. If a life buffed unit is in radius of an ally that died, that ally is resurrected and the life buff is consumed. Lasts 10 seconds.

**Manipulation**

1. Possess
Description = Possesses enemy units to fight for you for 5 seconds.
Left click = Click and hold. Radius increases the longer you hold at a single point.
Right click = Click and drag. Radius is defined by how big you set it.
Super = Click, drag, and release to throw "possession bombs" into the enemy lines. The bombs are a set small size.

2. Teleport
Description = 
Left click = 
Right click = 
Super = 

3. Confuse
Description = 
Left click = 
Right click = 
Super = 

4. Mirror Image
Description = 
Left click = 
Right click = 
Super = 

5. Telekinesis
Description = 
Left click = 
Right click = 
Super = 

6. Inspire
Description = 
Left click = 
Right click = 
Super = 

7. Calm
Description = 
Left click = 
Right click = 
Super = 

**Unholy**

1. Raise Dead
Description = 
Left click = 
Right click = 
Super = 

2. Summon Demon
Description = 
Left click = 
Right click = 
Super = 

3. Drain Life
Description = 
Left click = 
Right click = 
Super = 

4. Spectral Knights
Description = 
Left click = 
Right click = 
Super = 

5. Shadowbolt
Description = 
Left click = 
Right click = 
Super = 

6. Demonic Armor
Description = 
Left click = 
Right click = 
Super = 

7. Skeletal Charge
Description = 
Left click = 
Right click = 
Super = 

8. Conjure Bone
Description = 
Left click = 
Right click = 
Super = 

9. Summon Giant
Description = 
Left click = 
Right click = 
Super = 

10. Sacrifice
Description = 
Left click = 
Right click = 
Super = 

**Casting Mechanics**

Each spell can be charged for greater effects but consumes more prayer/soul power

Left click =  Mode 1 of the spell. Usually a 1 click or a drag and release mechanic.
              (Consumes power in a burst)
Right click = Mode 2 of the spell. Usually a click and hold mechanic.
              (Consumes power for as long as you hold)
Hold left + right click = The super version of the spell. Hold to charge it up. The more power you use the stronger the spell will be.

**Prayer and Soul Power**


**Influence and Territory**