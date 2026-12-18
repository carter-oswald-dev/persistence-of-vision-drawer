# Air Writer

Write glowing messages in mid-air by waving your phone. It runs in the browser, with nothing to install.

**Live demo:** open `index.html` on GitHub Pages (it needs HTTPS for motion sensors).

---

## Origin

In 2004 Nokia released the **Xpress-on Fun Shell** for the Nokia 3220. It was a swappable back cover with a vertical row of LEDs along one edge. When you waved the phone side to side, the LEDs flashed in time with the movement, and persistence of vision made a short message seem to float in the air. It was a clever accessory, but it needed special hardware and only worked with one phone model.

This project recreates that effect with **no extra hardware and no app**, using only a modern phone's screen and the motion sensors a web browser can already read.

## How the original worked

- A single column of LEDs (about 8 tall) along the edge of the shell.
- A simple motion sensor detected when the swing changed direction.
- After each turnaround, the shell flashed the message one column at a time, timed to spread across the swing.
- Your eye (or a camera) merged the columns into readable text.

## How this version works

| Nokia Fun Shell (2004) | Air Writer (browser) |
|---|---|
| Physical LED strip | A column of squares drawn in the centre of a black screen |
| Basic motion switch | Gyroscope + accelerometer via `DeviceMotionEvent` |
| Fixed hardware timing | Swing time measured live and averaged |
| One phone model | Any modern phone with a browser |

### Method

1. **Simulated LEDs.** The screen is black apart from one narrow column split into 7 squares. Each square is one "LED". Text uses a 5×7 bitmap font, similar to the original.
2. **Swing detection.** The browser reports rotation rate from the gyroscope many times a second. When the rotation flips direction past a threshold, that's a swing turnaround. A threshold with hysteresis filters out small shakes.
3. **Timing.** The time between turnarounds is averaged to estimate how long one swing takes. The message is spread across the middle part of the swing, with a "dead zone" at each end where the hand is slowing down.
4. **Direction.** On the return swing, columns are drawn in reverse so the text reads correctly both ways.
5. **Strobe.** Phone screens hold each frame for its whole duration (unlike LEDs, which can flash briefly), which smears the image while the phone moves. Leaving every other frame black sharpens the letters, much like the original's short LED pulses.

### Calibration

Everyone swings differently, and every phone's sensors and screen are different. Tap **Calibrate my swing**, then wave the phone for about 12 seconds as if writing "HELLO", starting with a swing to your right. The page records the motion sensors and works out:

- **Main motion axis:** which gyroscope axis your swing uses most, so it works whether you twist your wrist, sweep your arm, or hold the phone tilted.
- **Swing timing:** the median one-way swing time, and how much faster you swing one way than the other.
- **Speed curve:** how your speed changes through each swing (slow at the ends, fast in the middle). Columns are placed by *position* rather than time, so letters stay evenly spaced instead of squashed in the middle.
- **Dead zones:** how much of each end of the swing is too slow to draw in.
- **Direction:** which way is "forward" for the viewer, so text isn't mirrored.
- **Rough 3D path:** estimated swing width and up/down wobble in cm, from acceleration integrated over each swing with drift removed. This is the starting point for future motion correction.
- **Phone orientation:** tilt, from the gravity vector.
- **Capacity:** screen refresh rate, and how many columns fit in one swing, with a warning if your message is too long.

The result can be applied right away and saved as a JSON file (`air-writer-calibration.json`), which you can load again later or on another visit. It's also remembered in the browser.

### Why modern phones help

- **Better motion sensors.** Phones now have accurate gyroscopes as well as accelerometers. Rotation rate is far more reliable for timing a swing than acceleration alone.
- **High refresh rates.** At 60 Hz a half-second swing gives about 30 columns. 90 or 120 Hz screens give more columns, so you can fit longer or sharper messages.
- **OLED screens.** Pixels switch quickly and black is truly off, so you get less smearing and more LED-like flashes.
- **Colour.** Any colour, or a rainbow across the message, which the original single-colour LEDs couldn't do.
- **Web access to sensors.** Browsers can read motion data directly, so the whole thing is one static web page.

### Limits

- A screen is much dimmer than LEDs. Use it in a dark room, or capture it with a long-exposure photo.
- Each frame is held on screen for its whole duration (sample-and-hold), so some blur is unavoidable, especially on LCD phones.
- Timing assumes your swings are fairly regular. Smooth, even waves work best.

## Usage

1. Open the page on your phone (it must be served over HTTPS, e.g. GitHub Pages).
2. Type a message (A–Z, 0–9, `! ? . -` and ♥).
3. Tap **Start**. On iPhone, allow motion access when asked.
4. Hold the phone with the screen facing your viewer or camera and wave it side to side.

### Tuning tips

- **Text mirrored?** Turn on *Flip direction*.
- **Swings not detected?** Try another motion source, or lower the threshold.
- **False swings?** Raise the threshold.
- **No sensors / testing on a computer?** Use *Simulated swing*.

## Deploying to GitHub Pages

1. Create a repository and upload `index.html` and this `README.md`.
2. Go to **Settings → Pages**, choose the `main` branch and the root folder.
3. Open the URL GitHub gives you on your phone.

## Roadmap

- **Raster / light-painting mode:** draw a full image across a long-exposure photo, one column per position.
- **Motion correction:** shift the column up or down on screen to cancel hand wobble, and rotate it to cancel wrist tilt, using the gyroscope and accelerometer.
- **Camera tracking (experimental):** use the rear camera and optical flow to measure real position, combined with the motion sensors.

## Credits

Inspired by the Nokia Xpress-on Fun Shell for the Nokia 3220 (2004). Not affiliated with Nokia.
