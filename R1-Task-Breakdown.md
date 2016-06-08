###R1 TASK BREAKDOWN

####Core functionality
#####Machines
	- Convert all required machines to Europa machine path.
	- Remove all unneeded machines.
	- Move datanet/powernet behavior to a root object path.
	- Make terminal interfaces for all relevant machines.
	- Make terminals able to use TGUI for interfaces.
#####Atmospherics (Loganbacca)
	- ???
#####Fluids (Loganbacca)
	- ???
#####Conduits (Zuhayr)
	- Rigorously test existing networks, get it working reliably.
	- Integrate pipe networks (collaborate with Logan)
	- Integrate powernets.
#####Mob AI (Zuhayr)
	- Finish implementing old mobs.
	- Finish implementing required behaviors.
	- Polish/test/finalize PR.

#####Vehicles
	- Motorbike building
	- Multi-passenger vehicles
	- Vehicle momentum and inertia
	- Newmechs cleanup/balancing/testing
		
####QOL Backend
#####MySQL > native sqlite (Zuhayr)
#####Pruning and refactoring admin verbs
#####Pruning and refactoring player panel

####Design and brainstorming
#####Antagonists
	- Dead drops
	- Lovecraftian magic rituals
	- Smuggler
	- Serial killer
	- Cultist
#####Mode types
	- Cult
	- Uprising
	- Black tide
#####Z-level distribution
	- Borderworld
	- Europa

####Maps
#####General Europa map discussion/finalizing (required before other tasks)
		- Maintenance tunnels detail
		- Science dome detail
		- Government dome detail
		- Abyss level structure
		- Mines level structure
#####General Borderworld map discussion/finalizing (as above)
		- Deep forest structure
		- Mines/caves structure
		- Deep desert structure
		- Spaceport structure
		- General detail/content placement.
#####Random map generators
	- Port TheWelp's dungeon generator and integrate it
	- Ship ruin generator
	- Abyss tunnel generator
		
####Sprites

#####Jovian navy gear
		- Uniform
		- Hardsuit
#####Railgun component sprites for gun system