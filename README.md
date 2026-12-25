# cub3D

A 3D maze explorer in C built on **raycasting**, in the spirit of Wolfenstein 3D — a 42 Paris project by **nsmail** and **nkalkoul**.

## Features

- 1920×1080 first-person view rendered with MiniLibX
- Wall detection with the DDA algorithm
- A different texture for each wall orientation (north, south, east, west)
- Floor and ceiling colors read from the map file
- Wall collisions and smooth movement
- Map validation with explicit error messages

## Build and run

Runs on Linux with X11. On Debian and Ubuntu:

```bash
sudo apt install build-essential libx11-dev libxext-dev libbsd-dev
git clone --recursive https://github.com/zaboulaza/cub_3d.git
cd cub_3d
make
./cub3D maps/map.cub
```

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Move forward / backward |
| `A` / `D` | Strafe |
| `←` / `→` | Turn the camera |
| `Esc` | Quit |

## Map format

```
NO ./texture/nord-_1_.xpm
SO ./texture/sud-_1_.xpm
WE ./texture/west-_1_.xpm
EA ./texture/east-_1_.xpm
F 135,135,139
C 250,145,145

111111
1000N1
111111
```

`1` is a wall, `0` an empty space, and `N`, `S`, `E` or `W` the player's start position and direction. The map must be closed by walls, and textures must be 64×64 XPM files.
