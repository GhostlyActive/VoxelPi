# VoxelPi

A flight over 3D landscapes on the Raspberry Pi, written in Python. It uses the same idea as the helicopter game *Comanche* from 1992, which showed detailed mountains on computers without a 3D graphics card.

<p align="center">
  <img src="Media/Voxelpi_Graphics.gif" width="600" alt="A flight around a stepped pyramid between green hills and brown mountains, made of coarse pixels">
</p>

The whole program is a single file with about 300 lines. The library pygame opens the window and draws vertical lines, and the rest is calculated in Python. The project was made from October 2023 to February 2024.

[How it works](#how-it-works) · [Running it](#running-it) · [Controls](#controls) · [Settings](#settings) · [Other maps](#other-maps) · [License](#license)


## How it works

3D games usually build a landscape from many triangles. Here, two pictures are enough:

<p align="center">
  <img src="Media/Maps_to_Picture.png" alt="On the left two square maps of the same area: a gray height map and a color map with a river and mountains. A white dot marks the camera, and a yellow triangle its field of view. On the right the finished picture: a river that runs between meadows towards distant mountains.">
</p>

The picture is drawn from front to back. The program starts with a line across the landscape right in front of the camera, continues with a line a little further away, and so on. For every column of the screen, it looks up the height and the color at this place. Then it calculates how high the point is on the screen:

```
y = (camera height - terrain height) / distance × 350 + 70
```

Because of the division, distant mountains become smaller. The number 350 sets how steep the mountains look, and 70 is the position of the horizon, counted from the top. From this point, a vertical line is drawn down to the part that is already finished:

<p align="center">
  <img src="Media/Front_to_Back.png" alt="The same picture at four moments. At a distance of 75, only the front of the river and a slope are visible. At 130 and 250, the river and the mountain become complete. At 600, the distant mountains are there as well, drawn with fine stripes."><br>
  <sub>The landscape in both diagrams was generated for this page. The picture was drawn by the program.</sub>
</p>

For every column, the program remembers how high the picture already reaches. If a new point is lower than that, it is hidden behind a hill, and nothing is drawn.

Two tricks save a lot of time:

- The steps become larger with the distance, because small details are no longer visible there.
- Beyond a distance of 250, only every third column is calculated. This is where the fine stripes in the distance come from.

Even so, a single picture requires about 115,000 looks at the maps. With the low graphics setting, it is about 43,000.


## Running it

On Raspberry Pi OS, install the three libraries with this command:

```bash
sudo apt install python3-pygame python3-pil python3-numpy
```

The program also runs on other computers with Python. There, put the libraries into a virtual environment, because many systems no longer let `pip` install them for the whole computer:

```bash
python3 -m venv voxelpi-env
source voxelpi-env/bin/activate
pip install pygame pillow numpy
```

On Windows, the second command is `voxelpi-env\Scripts\activate`. Stay in the same terminal for the next step.

Then download the project and start it:

```bash
git clone https://github.com/GhostlyActive/VoxelPi.git
cd VoxelPi
python3 VoxelPi.py
```

Start the program inside the project folder, because it looks for the maps there. The frame rate is shown in the terminal.


## Controls

| Action               | Keyboard    | Mouse                                                 | Gamepad         |
| -------------------- | ----------- | ----------------------------------------------------- | --------------- |
| Forward and backward | `W` and `S` | Left and right button                                 | Directional pad |
| Left and right       | `A` and `D` |                                                       | Directional pad |
| Turn left and right  | `Q` and `E` | Hold the left button and move the mouse left or right | `LB` and `RB`   |
| Up and down          | `Y` and `X` | Hold the left button and move the mouse up or down    | `A` and `B`     |
| Low or high graphics |             |                                                       | `Start`         |

The keys are arranged for a German keyboard, where `Y` is next to `X`.

The numbers of the gamepad buttons depend on the controller and on the operating system. If a button does the wrong thing, change the numbers at the beginning of [`VoxelPi.py`](VoxelPi.py).


## Settings

The most important values are at the beginning of [`VoxelPi.py`](VoxelPi.py):

| Value                                              | Meaning                                                                                |
| -------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `SCREEN_WIDTH`, `SCREEN_HEIGHT`                    | Size of the window. If the program is too slow, a smaller width helps most             |
| `MAX_VIEW_DISTANCE`                                | How far you can see                                                                    |
| `QUALITY_HIGH`                                     | How fast the steps grow with the distance. A larger value is faster, but less accurate |
| `MAX_LINE_STEP_DISTANCE`                           | The distance from which only every third column is calculated                          |
| `INITIAL_CAMERA_POSITION`, `INITIAL_CAMERA_HEIGHT` | Where the flight starts                                                                |

These are the values for the high graphics setting. The low one uses `MIN_VIEW_DISTANCE`, `QUALITY_LOW` and `MIN_LINE_STEP_DISTANCE`.


## Other maps

<p align="center">
  <img src="Media/voxelpi.gif" width="600" alt="Two other landscapes: first gray mountains with a blue river, then green mountains with snow at a lake">
</p>

The program always loads the two files `height_map.png` and `color_map.png`. You can replace them with your own pictures. Both must have the same size, and the height map must be a grayscale picture. The recording shows two landscapes from earlier versions. These and many others are in the [maps folder of VoxelSpace](https://github.com/s-macke/VoxelSpace/tree/master/maps).

The folder [`OtherMaps/1`](OtherMaps/1) contains a second landscape. Its height map only has 512 × 512 pixels, so enlarge it to 1024 × 1024 first. Then set `INITIAL_CAMERA_HEIGHT` to 200, because the mountains are higher there.


## License

The code is released under the [MIT License](LICENSE). The method and the core of the calculation come from [VoxelSpace](https://github.com/s-macke/VoxelSpace) by Sebastian Macke, which is under the MIT License as well.

The maps are not covered by this license. They come from the game *Comanche* by NovaLogic and were taken from the same repository.
