<<<<<<< HEAD
## NFL Stat Tracker
A console-based C++ application for tracking player statistics across NFL and CFB positions.
  Built to practice C++ fundamentals, including pointer-to-member syntax, struct-based data modeling, and file persistence with ofstream/ifstream. Actively developed with a focus on clean, scalable design.

## Features
Add and remove players by position
Position-specific stat tracking (QB, RB, WR, TE, OL, DL, LB, DB)
Edit individual stats from an interactive menu
Data persists between sessions via file save/load

## Planned Features
Search and filter players
Sort players by stat
Sort Stats by Season
GUI interface
=======
## Football Stat Tracker

A console-based C++ app for recording player stats manually, built for a friends' league or fantasy group. Enter each player's stats yourself, edit them as games are played, and keep everything saved between sessions.

Built to practice C++ fundamentals, including pointer-to-member syntax, struct-based data modeling, and file persistence with ofstream and ifstream.

## Status
**Current version:** v0.0.1

**Known issues:**
- Repeated stat lookups during load (runs correctly, but not optimized)
- Unused fields for receiving yards after catch, yards per reception, and yards per target
- Data is only saved on a clean exit (option 4)

## Features
- Add and remove players by position
- Position-specific stat tracking for 14 positions
- Edit individual stats from an interactive menu
- Data persists between sessions via file save/load (saved to players.txt)

## Planned Features
- Search and filter players
- Sort players by stat
- Season-by-season stat tracking
- GUI interface
>>>>>>> 186be6f (Corrected README)

## How to Compile and Run
g++ -o stattrack stattrack.cpp
./stattrack

<<<<<<< HEAD
## Sample Output
```
NFL Stat Indicator v0.0.1

Menu:

1. Add Player
2. Remove Player
3. Player Stat Menu
4. Quit

Enter your choice:
1

Enter Name of Player:
patrick mahomes
Enter Position (QB, RB, WR, TE, OT, OG, C, DE, DT, OLB, ILB, CB, FS, SS):
qb

New Player added!

Menu:
...

3

Current Players:

Patrick Mahomes
Position: QB
Touchdowns: 0
Passing Yards: 0
Rushing Yards: 0
...

Please enter player # to edit (0 to cancel):
1. Patrick Mahomes

1

Please select a stat to edit for Patrick Mahomes
0. Cancel
1. Touchdowns: 0
2. Passing Yards: 0
...

2
5000

Stat updated!
```

=======
>>>>>>> 186be6f (Corrected README)
## Positions Supported
QB, RB, WR, TE, OT, OG, C, DE, DT, OLB, ILB, CB, FS, SS

