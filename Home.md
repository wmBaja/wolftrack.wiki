# WolfTrack Dashboard — User Guide

**Pack Motorsports Baja SAE**

---

## Overview

The WolfTrack Dashboard is a desktop application for visualizing telemetry from the Baja SAE data acquisition system. It can display **live CAN bus data** streamed from the DAQ hardware in real time, or **replay recorded log files** from past sessions.   
---

## The Interface at a Glance

![][image1]

| UI Element | Location | Purpose |
| :---- | :---- | :---- |
| ☰ Hamburger | Top-left | Opens the **File Manager** drawer |
| **Start/Stop Logging** | Top-center-right | Toggles DAQ session logging on the hardware |
| **Export** | Top-right | Converts a `.blf` log file to CSV or Excel |
| **Data Source** | Top-right | Connects to a live DAQ or loads a log file for playback |
| Dashboard Grid | Main area | Where widgets live — drag, resize, add, remove |

---

## 1\. Connecting to the DAQ (Live Mode)

Use this when the car is running and the DAQ is active on the network.

1. Connect your computer to the “Wolftrack” wifi network.  
2. Click **Data Source** in the top-right corner.  
3. Ensure **Live (DAQ)** is selected in the *Source Mode* toggle.  
4. Enter the DAQ's **host/IP address** and **port** (default `5500`) in the server row.  
   - Or click **Discover** to auto-detect DAQs on the local network.  
   - Previously used DAQs appear as **Recent Targets** chips — click one to fill in the fields.  
5. Optionally adjust the **Live Buffer Window** (default 15 s) — this controls how many seconds of history are kept in chart memory.  
6. Click **Connect**.

The dashboard will:

- Verify the DAQ's Flask API is reachable.  
- Check health (CAN bus status, DBC loaded, session state).  
- Subscribe to the live ZMQ stream.  
- Load the available signals from the active DBC.

### Health Indicators

After connecting, three health cards appear in the Data Source panel:

| Card | Values | Meaning |
| :---- | :---- | :---- |
| **Session** | `active` / `idle` | Whether the DAQ is actively logging |
| **CAN** | `ready` / `offline` | CAN bus interface status on the DAQ hardware |
| **DBC** | `loaded` / `missing` | Whether a DBC file is loaded on the DAQ |

### Connection States (status dot color)

| Color | Label | Meaning |
| :---- | :---- | :---- |
| 🟢 Green | Streaming | Live data flowing |
| 🔵 Blue | Ready | Connected, session not started |
| 🟡 Yellow | Connecting / Discovering | Transitioning state |
| 🔴 Red | Error | Connection failed — check the host/port |
| ⚫ Gray | Disconnected | No active connection |

### Stopping / Disconnecting

- **Stop** — ends the active streaming session but keeps the connection alive.  
- **Disconnect** — fully severs the connection to the DAQ.

---

## 2\. Starting and Stopping a Logging Session

This controls whether the DAQ hardware **writes data to a `.blf` log file**. It is independent of dashboard visualization.

- Click **Start Logging** in the nav bar (button turns red when active → label becomes **Stop Logging**).  
- The button is only enabled when a DAQ is connected and in a state that allows toggling.  
- The logging state is synchronized with the hardware button on the physical DAQ unit — if someone presses the hardware button, the dashboard reflects the change automatically.

---

## 3\. Replaying a Log File

Use this to review recorded data from a past session.

1. Click **Data Source** → select **Log File** in the *Source Mode* toggle.  
2. Click **Browse...** and select a `.blf` file.  
3. Set **Playback Speed** (0 \= instant load, 1x \= real time, up to 10x).  
4. Click **Apply & Start**.

The backend indexes the file and signals become available in all widgets. The status cycles through:

- **Indexing (n%)** — file is being processed.  
- **Ready** — paused, ready to play.  
- **Playing** — actively replaying.  
- **Finished** — playback reached the end of the file.

\[\!TIP\] Set playback speed to **0** to load the entire log instantly without waiting for real-time replay. This is the fastest way to inspect a full session.

---

## 4\. File Manager

Open with the **☰ hamburger icon** (top-left). The drawer slides in from the left and has two tabs:

### DBC Tab

DBC files define how raw CAN IDs and bytes are decoded into named signals with units (e.g., `EngineRPM`, `WheelSpeed_FL`).

| Action | How |
| :---- | :---- |
| Upload a DBC | Click **Upload DBC** and select a `.dbc` file |
| Set active DBC | Click a file in the list — it highlights in blue |
| Delete a DBC | Hover over a file and click the trash icon |

\[\!IMPORTANT\] The active DBC must match the CAN database used when the log was recorded. Using the wrong DBC will result in garbled or empty signal data.

### Logs Tab

Shows log files available on the connected DAQ's API (`/api/logs`).

| Action | How |
| :---- | :---- |
| Refresh the list | Click **Refresh** |
| Download a log | Hover over an entry and click **Download** |

The currently active recording is highlighted with a green dot. Log entries show file size and date when available.

---

## 5\. Widgets

Widgets are the individual data panels on the dashboard grid. The layout is fully customizable and **saved automatically to local storage** between sessions.

### Adding Widgets

**Right-click** on any empty area of the dashboard grid to open the context menu:

- **Add Base Widget** — a blank container (extend this for custom views)  
- **Add Chart Widget** — a time-series line chart powered by uPlot  
- **Clear All Widgets** — removes everything (prompts for confirmation)

New widgets are placed at your cursor position on the grid.

### Moving & Resizing

- **Drag** a widget by its **header bar** to reposition it.  
- **Drag the resize handle** (bottom-right corner) to change its size.  
- Widgets can overlap — the layout does not enforce collision avoidance.

### Widget Context Menu

**Right-click on any widget** to access:

| Option | Description |
| :---- | :---- |
| **Configure Signals** | Open/close the signal picker for this widget |
| **Edit Title** | Rename the widget inline |
| **Refresh** | Re-query data (log mode) or clear live buffers (live mode) |
| **Duplicate** | Clone the widget one cell down-right |
| **Delete** | Remove the widget permanently |

You can also **double-click the widget title** to rename it directly.

### Configuring Signals (Chart Widget)

1. Right-click the widget → **Configure Signals**.  
2. The signal configuration panel replaces the chart content.  
3. Browse the **Signal Tree** — signals are organized hierarchically by CAN message/node.  
4. Click a signal to add it; click the `×` on an active tag to remove it.  
5. Click **Done** to save and return to the chart.

\[\!NOTE\] Signals only appear in the tree after a DBC has been loaded and a data source has been connected/applied. If the tree is empty, check the Data Source panel and the active DBC.

---

## 6\. Chart Widget

The Chart Widget renders time-series data for one or more signals using uPlot (a high-performance canvas chart).

| Scenario | Behavior |
| :---- | :---- |
| **Single signal** | Renders directly from the ring buffer (live) or log buffer |
| **Multiple signals** | Data is bucket-sampled into \~1000 points for aligned rendering |
| **Live mode** | Scrolling window of the last N seconds (set by Live Buffer Window) |
| **Log mode** | Chart scrubs forward in time as playback progresses |

If no signals are configured, the widget shows an empty state with a **Configure** button.

---

## 7\. Exporting Log Data

Converts a raw `.blf` log file into a human-readable spreadsheet using the active DBC for decoding.

1. Click **Export** in the nav bar.  
2. Click **Browse...** and select a `.blf` file.  
3. Choose your **Timestamp Time Zone** (Eastern by default).  
4. Select the output **Format**: **CSV** or **Excel (XLSX)**.  
5. Click **Export** — the file downloads automatically when ready.

\[\!TIP\] The export tool is standalone — you don't need to be connected to a DAQ. Just upload any `.blf` file and a compatible DBC.

---

## 8\. Sensor Reference

The following sensors are supported by the current firmware and appear as signals in the DBC:

| Signal | Unit | Source |
| :---- | :---- | :---- |
| Engine RPM | RPM | Hall-effect pulse counter on AVR128DB32 |
| Wheel Speed (FL/FR/RL/RR) | RPM / km/h | AS5600 analog sensor (3:1 gear ratio) |
| Engine Coolant Temp | °C | MLX90614 IR sensor (I²C, rear node) |
| GPS Position | lat/lon | Serial GPS module |
| CAN Bus health | — | DAQ software layer |

---

## 9\. Troubleshooting

| Problem | Check |
| :---- | :---- |
| Data Source shows **Error** | Verify the DAQ IP/port. Ensure `wolftrack-visualizer` is running on the DAQ. |
| Signal tree is empty | Confirm a DBC is selected in the File Manager and a data source is connected. |
| Chart shows no data | Right-click the widget → **Configure Signals** and verify signals are assigned. |
| Log playback stuck at "Indexing" | Large files take longer. Wait for it to reach 100%, or use a smaller file. |
| Logging button grayed out | You must be connected to a DAQ first. |
| Export fails | Ensure the `.blf` file matches the currently loaded DBC schema. |

[image1]: <data:image/png;base64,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>