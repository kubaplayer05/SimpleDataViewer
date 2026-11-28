# Simple Data Viewer

A LabVIEW application for browsing multichannel measurement data. It loads a text file with one X column and many channel columns, shows the selected channel on a graph and its numerical derivative on a second graph, and lets you step through channels with buttons or the keyboard.

Built as an assignment for the course *Wstęp do graficznych języków programowania* (Introduction to Graphical Programming Languages).

<p align="center">
  <img src="docs/images/signal-graph.png" alt="Signal graph of channel 128 exported to the clipboard" width="420">
  <br>
  <em>Channel 128 of the test file, copied straight from the app with the <code>c</code> shortcut.</em>
</p>

## Features

- Load a measurement file and display any channel together with its derivative
- Graph caption shows the file name, the legend shows the channel number
- Step through channels with **Next / Previous** or the **← / →** arrow keys
- **Press and hold** Next / Previous to scroll through channels continuously
- **+128** option to skip the first 128 channels, which are often dead
- Press **c** to copy the graph to the clipboard as an image
- Vertical axes use SI prefixes (`4M`, `500k`)
- Closing the window stops the program but keeps the front panel open
- Event-driven, with no polling: CPU usage stays near 0% while idle

## Requirements

- LabVIEW 2025 Q3 or newer (the project was developed in 2025 Q3)
- Tested on Windows

## Getting started

1. Clone the repository and open `simpleDataViewer.lvproj`.
2. Open and run `Main.vi`.
3. In **File Path**, choose `Files/TestScan_synthetic.dat`.
4. Browse channels with the buttons or arrow keys.

## Data file format

Plain text, tab-separated, with a dot as the decimal separator:

| Column | Content |
|---|---|
| 1 | X axis (threshold) |
| 2 … N+1 | channels 0 … N−1 |

The number of channels is read from the file, so it isn't hard-coded to 256.

## Controls

| Control | Action |
|---|---|
| File Path | Load a file and display the current channel |
| Next / → | Next channel (hold the button to scroll) |
| Previous / ← | Previous channel (hold the button to scroll) |
| +128 | Restrict channels to 128 and above |
| c / C | Copy the signal graph to the clipboard |
| STOP or window close | Stop the program |

## Project structure

```
SimpleDataViewer/
├── simpleDataViewer.lvproj
├── Main.vi                       # main VI: event loop and front panel
├── Controls/
│   ├── Viewer_Data.ctl           # typedef: program state
│   └── Step_Direction.ctl        # typedef: None / Next / Previous
├── Vis/                          # subVIs
├── Files/
│   └── TestScan_synthetic.dat    # synthetic test data
└── docs/images/                  # images for this README
```

| subVI | Purpose |
|---|---|
| `Load_Data_File.vi` | Read the file, split it into the X axis and channel data |
| `Step_Channel.vi` | Step the channel in a direction and clamp it to the allowed range |
| `Set_Repeat.vi` | Turn press-and-hold repetition on or off (direction + timeout) |
| `Prepare_Channel_Plots.vi` | Pick the channel, compute its derivative, build XY data for both graphs |
| `Derivative.vi` | Numerical derivative for non-uniform X |
| `Neighbor_Difference.vi` | Difference between the neighbors of each element |
| `Update_Graph_Labels.vi` | Set the graph captions (file name) and legends (channel number) |
| `Copy_Graph_To_Clipboard.vi` | Export the graph image to the clipboard and notify the user |

## Assumptions

Where the assignment left room for interpretation:

- Channels are numbered from 0 (channel = file column − 1).
- At the end of the range the channel stops; it doesn't wrap around.
- With **+128** the range is 128 … N−1. The option is ignored for files with 128 channels or fewer.
- The `c` shortcut copies the left (signal) graph, because the assignment mentions a single graph.
- "SI units" on the vertical axes: counts have no unit, so the axes use SI prefixes (k, M).
- A file that fails to load shows an error dialog and keeps the previously loaded data.
- Navigation controls are meant to be used after a file has been loaded.

## Test data

`Files/TestScan_synthetic.dat` is **synthetic** data generated for testing, not a real measurement. It has the same layout as the real files: 201 threshold points from 0 to 100 and 256 channels.

- Channels 0–127 contain low-level noise, imitating dead channels.
- Channels 128–255 contain a large noise edge near threshold 0 and a step around threshold 50–70.
