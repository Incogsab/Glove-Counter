# INEO TECH Glove Counting System

A web-based production monitoring app that counts gloves automatically from
four weighing scales and shows the results live on a dashboard.

## What it does
- Reads weights from 4 scales: Left Good, Right Good, Left Rejected, Right Rejected
- Counts a glove each time a stable weight is detected on a scale
- Shows live counts (Today / Shift / Total), an hourly trend chart and a good-vs-rejected ratio
- Keeps weight data in the background for QC: averages, min/max, standard deviation, weight distribution and a left vs right comparison
- Stores a history of every count event, with batch and operator
- Exports reports to Excel (.xlsx) and CSV
- Settings pages for scale ports, batch details and counting thresholds

## Tech
Node.js, Express, WebSocket, vanilla HTML/CSS/JS. Includes a simulator
for testing without hardware. Serial (RS-232/USB) support for the scales
via `serialport`.

## Run
    npm install
    npm start
Then open http://localhost:3000

## Status
Simulation mode works. Real i40-DR serial protocol still to be confirmed.
