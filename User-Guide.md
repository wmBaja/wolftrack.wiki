# WolfTrack Dashboard — User Guide
### Pack Motorsports Baja SAE

---

## Overview

The WolfTrack Dashboard is a desktop application for visualizing telemetry from the WolfTrack data acquisition system. It can display **live CAN bus data** streamed from the DAQ hardware in real time, or **replay recorded log files** from past sessions.   
---

## The Interface at a Glance

![overview](images/overview.png)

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

[image1]: images/overview.png

