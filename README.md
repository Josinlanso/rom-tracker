# Range of Motion Tracker

A lightweight, browser-based dashboard for recording and tracking joint range-of-motion (ROM) measurements during rehabilitation. It runs as a single HTML file, with no installation, backend or external libraries.

**Live demo:** https://YOUR-USERNAME.github.io/rom-tracker/

## Overview

Range-of-motion assessment is a core part of rehabilitation, especially for upper limb recovery. Clinicians usually take goniometer readings and record them on paper or in a spreadsheet, which makes it hard to compare sessions or sides. This tool gives a simple digital way to record readings, compare them against reference values and see progress over time.

## Features

- **Interactive goniometer dial:** drag the dial or type an angle to record a reading, with live feedback on percentage of normal range.
- **Nine upper-limb movements:** shoulder flexion, abduction, external rotation and internal rotation; elbow flexion; forearm supination and pronation; wrist flexion and extension.
- **Reference ranges:** each movement is compared against commonly cited AAOS normal values, marked on the dial and the chart.
- **Detailed records:** patient name or ID, side (left or right), active or passive movement, pain score (0–10) and free-text notes.
- **Progress chart:** angle over successive sessions for each side, plotted against the normal range.
- **Summary indicators:** latest reading, change since the first session and left-vs-right symmetry percentage.
- **Session history:** a table of all measurements with the option to delete entries.
- **CSV export:** copy all records to the clipboard for use in a spreadsheet.
- **Light and dark mode:** follows the device setting, and works on desktop and mobile.

## How to use

1. Enter a patient name or ID.
2. Choose the movement and the side being measured.
3. Set the measured angle by dragging the dial or typing a value.
4. Choose active or passive, add a pain score and optional notes.
5. Click **Save measurement**. The chart and history update immediately.

Entering the same patient name filters the chart to that patient's sessions.

## Running locally

Download `index.html` and open it in any modern browser. There is nothing to install or build.

## Data and privacy

All data is stored in the browser's local storage on the device being used. Nothing is sent to a server, and nothing is shared between users or devices. Clearing browser data will erase saved records, so use **Copy CSV** to keep a backup.

## Technology

Plain HTML, CSS and JavaScript, with SVG used for the dial and chart. There are no frameworks or dependencies.

## Limitations

- Angles are entered manually from a goniometer reading. The app does not measure angles itself.
- Data stays on one browser and one device.
- The app is designed for educational and record-keeping use and is not a certified medical device.

## Possible future work

- Per-patient target angles and goal tracking
- More joints, including lower-limb movements
- Entering readings from wearable or inertial sensors
- Downloadable reports

## Disclaimer

This tool supports clinical record-keeping and is not a diagnostic device. Clinical decisions should be made by qualified professionals.
