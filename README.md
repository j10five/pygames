# pygames
River Game:
Cartoonish, lighthearted, fast-paced, Set-style recognition game. Single-player and multi-player (2-4 players) versions. Game launch is at riverbank where there is an unmotorized watercraft (canoe, kayak, swan boat, innertube, wooden raft, rubber duck boat, pool noodle, paddle board) rental stand, and a hill-Billy proprietor standing by whistling a folkish but melodic toon. On the rental shed, is the game menu, which is only one selection - single player or multi player. If multi player is selected, secondary menu is offered where 2-4 players is selected and game session is selected from 2 minutes, 3 minutes, or 5 minutes. After menu selection(s) are made, player(s) are randomly assigned one of the distinct water craft (used in multi-player to distinguish players). To start, the player(s) float into the river on the rented craft, while on the bank, the hill-billy, craft rental proprietor waves goodbye to the player(s) and says, "Have fun y'all! I'd be much obliged if y'all'd grab up any litter you see floating round!" The bank fades off screen and for the rest of the game, the player(s) are floating in the river water which fills the screen. 


Player(s):
Players float on the assigned craft in a manner consistent with buoyancy and water current physics. Controls are mouse-click to move to the clicked location or screen tap on devices with touch screen. 
In multi-player, players colliding will result in bumper-boat physics. The force of the "bounce" is determined by the distance covered by each player in the movement that resulted in the collision. Distance traveled leading up to the collision should result in that players speed and mass being amplified. In this way, players can intentionally knock other players about the river attempting to put them off of collecting targeted objects.  

Objective of game:
Player(s) collect floating objects appearing on the screen. 
player can play for score - encouraged to take risks by making decisions as fast as possible
player can play for clock - lazy river style, clock keeps going as long as score is >0 in single-player only

Objects:
All objects belong to one of five Categories (Silhouette)	and are one of three colors (Red, Yellow, Green)
Category 1 is Soda Cans (Cylinder)-	Red Cola Can, Yellow Lemonade Can, Green Ginger Ale Can
Category 2 is Produce (Organic)	- Red Apple Core, Yellow Banana Peel, Green Cabbage
Category 3 is Footwear (L-Shape) - Red Sneaker, Yellow Rain Boot, Green Flip-Flop
Category 4 is Pool Toys (Whimsical)- Red Inner Tube, Yellow Rubber Duck, Green squeaky alligator toy
Category 5 is Sports balls (Round)	- Red dodge ball, Yellow Tennis ball, Green billiards ball

Objects randomly appear floating in the water. They can float on screen from off screen, and they can also float up to appear on screen from having been under the surface of the water anywhere on screen. The objects bob along in the water and float, whimsically moving in a manner consistent with buoyancy and water current physics and can also exit the screen edge in this manner. 

When an object is collected, it becomes the "last collected object"
If an object is collected and shares either category or color with the "last collected object", score drops to zero (and clock is set to zero for single-player - essentially session end)
If score drops to zero, game clock is reset to zero in single player version

HUD:
Current Score (for each player displayed in four corners of screen)
High Score (for game instance in single-player only)
Game Clock (counts forward from zero and records how many HH:MM:SS have passed since score was = 0 in single-player version. counts backwards beginning at HH:MM:SS selected as session length in multi-player version)
High Score Clock (longest game clock achieved for game instance in single-player only) 
Game score and clock begin at zero for single player
Games scores begin at zero and game clock begins at selected round length for multi-player

scoring rules: 
If player clicks an object, they collect it, trigger the start of the game clock (in single-player), and are awarded points:
	in any 10 second epoch:
		+1 point each for collecting object 1 & 2
		+2 points for collecting 3rd object
		+4 points for collecting 4th object
		+8 points for collecting 5th object
		+16 points for collecting 6th object
		+32 points for collecting 7th object
		+64 points for collecting 8th object
		+128 points for collecting 9th object
		+256 each point for collecting 10 or more objects

Passing time without scoring (single-player version only):
A player can allow for 10 seconds of time to pass without scoring, without suffering a penalty of points reduction. However, if 10 seconds pass and a player does not collect any objects resulting in positive scoring, a points reduction mechanic is triggered and only stopped by the player scoring a positive point. 
The points reduction mechanic begins with a penalty of 1 point subtracted from the player score per second, but the reduction rate doubles for every 
10 points of score reduction. 
