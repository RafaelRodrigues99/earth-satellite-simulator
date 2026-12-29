# Earth Satellite Simulator

A 3D visualization of a satellite in a circular orbit around Earth, built with Python and VPython. The scene shows a textured Earth, a white orbital path and a red satellite.

## Run locally

With Python 3 and Git installed, run the following commands in a terminal.

```sh
git clone https://github.com/RafaelRodrigues99/earth-satellite-simulator.git
cd earth-satellite-simulator
python -m pip install vpython
python main.py
```

If you already have the project, open a terminal in the folder containing `main.py` and run the last two commands. If your system uses `python3`, use it for both commands.

The animation runs continuously. Press **Ctrl+C** in the terminal to stop it.

## Explore the model

The satellite moves in the XY plane at a fixed angular step. Change these values near the top of [main.py](main.py) and restart the script to see the effect.

| Parameter | Default | Meaning |
| --- | ---: | --- |
| `ray_earth` | 6,371 km | Earth’s radius |
| `ray_orbit` | 42,164 km | Distance from Earth’s centre to the satellite |
| `angle_step` | 0.02 rad | Angle advanced per animation frame |

Try halving `angle_step` to 0.01. The satellite will take twice as many frames to complete an orbit. Changing the orbital radius alone leaves the angular step unchanged because the model does not calculate gravitational forces.

## Author

Rafael Rodrigues
