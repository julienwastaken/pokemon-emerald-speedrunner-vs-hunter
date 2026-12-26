# Pokémon Emerald: Speedrunner vs Hunter

A mod for Pokémon Emerald, built on the pret/pokeemerald decompilation,
that lets two players play on separate games but see and interact with
each other, for a challenge inspired by Dream's Minecraft Speedrunner vs
Hunter series.

## Features
- Live player positions: each player sees the other's character on the map
- PvP link battles that start from line of sight
- Shared item and trainer flags
- Challenge modifications, including increased EXP yield and a cooldown on
  Fly HM use

## How it works
Each player runs their own mGBA window, and the games are kept in sync
through a Lua script that runs every frame and reads and writes data,
including:

- **Flags** for regular trainers, non-essential items, and certain story
  sections
- **Player position**, which shows each player on the other's screen and
  is used to start PvP battles
- **Link-cable packets**, which replicate a physical link cable so PvP
  battles can use Emerald's link battle mechanic

## Requirements
- mGBA 0.10 or newer (for Lua scripting)
- The pokeemerald build tools: see the
  [install guide](https://github.com/pret/pokeemerald/blob/master/INSTALL.md)

## Setup and running
1. Clone the repo and build it (`make`)
2. Open the built ROM in two mGBA windows
3. Run the host script (host.lua) in one window and the client (client.lua) script in the other

## Status
Works between two computers on the same local network. Support for
separate networks is planned.

## Credits
Built on [pret/pokeemerald](https://github.com/pret/pokeemerald).
