# DSP Audio Signal Analysis

Real-time sound analysis with an Arduino microphone and a Python desktop app.

The Arduino reads a microphone sensor and prints the peak-to-peak level of every 50 ms window over serial. A Python app (Tkinter and Matplotlib) plots that level live, learns the noise baseline of the room in the first seconds, and labels the sound calm, normal or angry.

**Project page:** https://yousef220.github.io/DSP_PROJECT/

## How it works

1. The microphone module is read on analog pin A0.
2. Every 50 ms the Arduino takes the highest and lowest sample in that window and prints the difference (peak to peak) at 9600 baud.
3. The Python app reads one number per line and keeps the last 120 in a rolling window, which it plots.
4. The first 50 readings set the baseline for the room. After that every new value is compared with the running mean:
   - below baseline + 10, the state is calm
   - below baseline + 40, the state is normal
   - anything higher is angry
5. The plotted line is smoothed over three points and the level bar shows the current value.

## Hardware

- Arduino Uno
- microphone sensor module with an analog output

| Sensor | Arduino |
| --- | --- |
| OUT | A0 |
| VCC | 5V |
| GND | GND |

## Software

Python 3 with Tkinter, Matplotlib, NumPy and PySerial.

## Run it

1. Upload `arduino_code.ino` to the Arduino and wire the sensor as in the table above.
2. Install the Python packages:
   ```bash
   pip install pyserial numpy matplotlib
   ```
3. Set `SERIAL_PORT` at the top of `python_gui.py` to your port: `COM3` on Windows, `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux, `/dev/cu.usbmodem...` on macOS.
4. Run `python python_gui.py`, type a name and an age, and press Start.

## Files

| File | What it is |
| --- | --- |
| `python_gui.py` | the desktop app: serial reading, live graph, classification |
| `arduino_code.ino` | the sketch that samples the sensor and prints the level |
| `index.html` | the project page served by GitHub Pages |
| `Technical_Report.pdf` | full project report |
| `audio_presentation.pdf` | presentation slides |
| `Recording.mp4` | demo video of the system running |
| `banner.jpeg` | project banner |

## Notes and limits

- The classification is threshold-based on the peak-to-peak level, not a trained model. The three states depend on microphone gain and room noise, which is why the app learns a baseline at the start instead of using fixed numbers.
- The Arduino sends one number per line and the app only reads. The graph window is fixed at 120 points and the level axis at 0 to 700.
- The name and age typed at the start are only shown in the window title and the header. Nothing is stored or sent anywhere.
