# EyeLink starter tool for PsychoPy

A small tool for using the lab's EyeLink eye tracker from Python. It does two jobs:

1. **Run it on its own** to check the tracker: set up the camera, calibrate, validate, watch the gaze live, and save
   the eye-data file (the EDF).
2. **Import it into your own PsychoPy experiment** so that you get calibration, recording, event markers and an online
   fixation check with a few lines of code.

It contains nothing about any particular experiment.

## The files

| File | What it is | Needed? |
|---|---|---|
| `eyelink_tool.py` | The tool: the `EyeLinkSession` class and the stand-alone menu | Yes |
| `EyeLinkCoreGraphicsPsychoPy.py` | SR Research's calibration screen (draws the camera image and the calibration targets in a PsychoPy window) | Yes. **Not included, see below** |
| `eyelink_numpy_compat.py` | A small fix. With numpy version 2, the camera view prints an error on every frame; this stops it | Recommended |

All three must sit in the **same folder** as your experiment script.

`EyeLinkCoreGraphicsPsychoPy.py` belongs to SR Research and its licence does not allow passing copies around, so it is
not in this package. Get it from De-Wei, or from the PsychoPy examples that come with the EyeLink Developers Kit
installed on the experiment computer. Use it unchanged.

## Before you start

- Python needs two packages: **PsychoPy** and **pylink** (SR Research's Python library for the EyeLink). On the
  experiment computer, ask De-Wei which Python environment already has both. Do not install anything there yourself.
- The Host PC (the eye tracker's own computer) must be switched on and showing the EyeLink screen.
- The default Host PC address, `100.1.1.1`, is the EyeLink standard. Change it only if the connection fails and you
  know the lab uses another.

## Part 1: run the tool

In a terminal, in this folder, with the right environment active:

```
python eyelink_tool.py
```

A start-up box appears:

| Field | Meaning |
|---|---|
| Mode | `live` = the real tracker. `dummy` = no tracker; the mouse plays the eye (for trying things at your desk) |
| Host PC address | Leave as it is |
| EDF name | Name of the data file on the Host PC. At most 8 letters, digits or underscores |
| Calibration type | `HV9` = nine points (the usual choice) |
| Screen number | Which monitor shows the stimuli. If the wrong one lights up, try the other number |
| Full screen | Leave ticked for real use |
| Save EDF in folder | Where the data file is copied to at the end |

Then a menu appears on the stimulus screen:

| Key | What happens |
|---|---|
| **C** | Opens the EyeLink set-up screen (keys below) |
| **G** | Live gaze check: look at the dot. A marker follows your gaze, green inside the circle, red outside. SPACE to go back |
| **D** | Drift check: look at the target and press SPACE. It reports how far off the tracker is |
| **ESCAPE** | Finish. The EDF is copied to this computer with the date and time in its name |

Inside the EyeLink set-up screen (these keys are SR Research's, not this tool's):

| Key | What happens |
|---|---|
| ENTER | Show or hide the camera image. Use it to position and focus on the eye |
| C | Calibrate. The participant looks at the dot; press SPACE to accept the first point, then it advances by itself |
| V | Validate. Same procedure; it measures how good the calibration is |
| ENTER (after calibrating or validating) | Accept the result |
| ESCAPE | Leave the set-up screen |

A usual session: **C**, then ENTER to adjust the camera, **C** to calibrate, ENTER to accept, **V** to validate,
ENTER to accept, ESCAPE. Then **G** to see for yourself that gaze lands on the dot.

## Part 2: use it in your own experiment

```python
from psychopy import visual, core
from eyelink_tool import EyeLinkSession

# 1. Connect first, then open the window, then hand the window over.
eyetracker = EyeLinkSession(mode="live", edf_name="myexp")   # "dummy" at your desk, "off" for no eye tracking
eyetracker.connect()
win = visual.Window(fullscr=True, screen=0, units="pix", color=(0, 0, 0))
eyetracker.setup_graphics(win)

# 2. Calibrate once before the trials (opens the set-up screen described above).
eyetracker.calibrate()

fixation = visual.Circle(win, radius=6, fillColor="white", units="pix")

for trial in range(1, 11):
    # 3. Record one trial.
    eyetracker.start_recording("Trial {}".format(trial))
    eyetracker.send_message("TRIALID {}".format(trial))

    broke_fixation = False
    for frame in range(120):                        # your stimulus goes here
        fixation.draw()
        win.flip()
        if frame == 0:
            eyetracker.send_message("STIM_ONSET")   # a marker in the data file
        if not eyetracker.is_fixating(radius_px=60):
            broke_fixation = True
            break

    eyetracker.send_message("TRIAL_END broke_fixation={}".format(int(broke_fixation)))
    eyetracker.stop_recording()

# 4. Always finish with close(): it copies the data file from the Host PC.
eyetracker.close(save_folder="data")
win.close()
core.quit()
```

What each call does:

| Call | What it does |
|---|---|
| `connect()` | Connects and opens the data file on the Host PC |
| `setup_graphics(win)` | Tells the tracker your screen size and lets it draw on your window. Once, after the window exists |
| `calibrate()` | Opens the set-up screen. Call it again any time, for example in a break |
| `drift_correct()` | One-target check, for example before each block |
| `start_recording(label)` / `stop_recording()` | Record. Gaze can only be read in between |
| `send_message(text)` | Writes a time-stamped marker into the data file. This is how you later find your trial events |
| `get_gaze()` | Newest gaze position `(x, y)`, or `None` during a blink or when the eye is lost |
| `is_fixating(x, y, radius_px)` | `True` when gaze is within `radius_px` of that point |
| `close(save_folder)` | Stops, copies the EDF to this computer and disconnects |

## Things worth knowing

- **Units.** All positions are in pixels from the screen centre, x to the right and y up (PsychoPy's `pix` units).
  Open your window with `units="pix"`, or convert your own positions.
- **One sample is not a fixation break.** `is_fixating()` reads a single sample, and a single noisy sample or a blink
  returns `False`. In a real experiment, count a break only after several frames in a row are outside.
- **The data file on the Host PC is overwritten** the next time the same EDF name is used. The copy made by `close()`
  has the date and time in its name, so those do not overwrite each other.
- **If the script crashes before `close()`**, the data are still on the Host PC but not on your computer. Wrap your
  trial loop in `try: ... finally: eyetracker.close(...)`, as `eyelink_tool.py` does in its own `main()`.
- **Calibration background.** The calibration screen uses your window's colour, so the pupil is the size it will be
  in your experiment. Calibrate on the background you will actually use.
- **Sampling rate.** The tool keeps whatever the Host PC is set to. To fix it from the script:
  `EyeLinkSession(..., sample_rate=500)`.
- **Timing.** `get_gaze()` and `send_message()` are fast enough to call every frame.

## If something goes wrong

| What you see | Likely cause |
|---|---|
| "pylink or EyeLinkCoreGraphicsPsychoPy.py could not be imported" | Wrong Python environment, or the SR Research file is not in this folder |
| "Could not connect to the EyeLink" | Host PC off or not on the EyeLink screen; network cable; wrong address |
| The menu does not react to keys | Click once on the stimulus window so that it has the keyboard |
| Gaze check says "No gaze signal" in `live` mode | The tracker has lost the eye: go back to **C** and check the camera image |
| The console fills with "numpy.float64 object cannot be interpreted as an integer" | `eyelink_numpy_compat.py` is not in this folder |

## Status

Written 27 November 2026 from the EyeLink code of a working experiment on the lab rig (EyeLink 1000, Windows,
PsychoPy with the pyglet window type). The tool's own logic was checked with a simulated tracker only. **It has not
yet been run on the rig**: do one full pass through Part 1 with a real eye before relying on it.
