# WolfTrack Dashboard — User Guide
### Pack Motorsports Baja SAE

---

## Overview

The WolfTrack Dashboard is a desktop application for visualizing telemetry from the WolfTrack data acquisition system. It can display **live CAN bus data** streamed from the DAQ hardware in real time, or **replay recorded log files** from past sessions.

---

## Quick Start

### ⬇️ Installation

Download the latest release from the [here](https://github.com/wmBaja/wolftrack-dashboard/releases/latest/).

### 🛜 Viewing Live Data
1.  **DBC**: Open the **File Manager** (☰) and upload/select your `.dbc` file.
2.  **Connect**: Click **Data Source** (top-right), enter the DAQ IP, and click **Connect**.
3.  **Widgets**: Right-click the grid to add a **Chart Widget**, then right-click the widget to **Configure Signals**.

### 📂 Replaying a Log
1.  **DBC**: Ensure the correct `.dbc` is selected in the File Manager.
2.  **Load**: Click **Data Source** → **Log File** → **Browse** for a `.blf` file.
3.  **Play**: Click **Apply & Start** and use the playback controls at the bottom.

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

## 1. Setup: DBC Management

Before visualizing data, you must load a **DBC file**. This file acts as a dictionary, telling the dashboard how to translate CAN messages into readable signals like `Engine RPM` or `Wheel Speed`.

1.  Click the **☰ Hamburger icon** in the top-left to open the **File Manager**.
2.  In the **DBC Tab**, click **Upload DBC** to add a new `.dbc` file from your computer.
3.  **Select** a file from the list (it will highlight in blue) to make it the active decoder.
> **NOTE:** DBC will be saved for future sessions. They can be deleted by clicking the trash icon next to the file name. 

![DBC Manager](images/dbcManager2.png)

> [!IMPORTANT]
> The active DBC must match the firmware version on the car. Using the wrong DBC will result in "No Signals Found" or garbled data.

---

## 2. Live Telemetry

Use this when the the DAQ is active and on the network.

1. Connect your computer to the “Wolftrack” wifi network.  
2. Click **Data Source** in the top-right corner.  
3. Ensure **Live (DAQ)** is selected in the *Source Mode* toggle.  
4. Enter the DAQ's **host/IP address** and **port** (default `5500`) in the server row.  
   - Or click **Discover** to auto-detect DAQs on the local network. Discovered DAQs will be added to the **Discovered DAQs** list.  
   - Previously used DAQs appear be added to the **Recent Targets** list.  
5. Optionally adjust the **Live Buffer Window** (default 15 s) — this controls how many seconds of history are kept in chart memory.  
6. Click **Connect**.
7. Click **Start** to begin live data streaming.

![Connection Panel](images/daqConn1.png)

The dashboard will:

- Verify the DAQ's Flask API is reachable.  
- Check health (CAN bus status, DBC loaded, session state).  
- Subscribe to the live ZMQ stream.  
- Load the available signals from the active DBC.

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

![Connection Panel](images/daqConn3.png)

### Starting and Stopping Hardware Logging

This controls whether the DAQ hardware **writes data to a `.blf` log file**. It is independent of dashboard visualization.

- Click **Start Logging** in the nav bar (button turns red when active → label becomes **Stop Logging**).
- The logging state is synchronized with the hardware button on the physical DAQ unit.

![Software Logging](images/dashboardStartStop.png)![Hardware Logging](images/daqStartStop.jpg)

---

## 3. Data Analysis: Replay & Export

Use this to review recorded data from a past session.

1. Click **Data Source** → select **Log File** in the *Source Mode* toggle.  
2. Click **Browse...** and select a `.blf` file.  
3. Set **Playback Speed** (0 \= instant load, 1x \= real time, up to 10x).  
4. Click **Apply & Start**.

The backend indexes the file and signals become available in all widgets. The status cycles through:

- **Indexing** — file is being processed.  
- **Ready** — paused, ready to play.  
- **Playing** — actively replaying.  
- **Finished** — playback reached the end of the file.

![Log Playback](images/logPlayback1.png)

### Exporting Log Data

Converts a raw `.blf` log file into a human-readable spreadsheet (CSV or Excel) using the active DBC for decoding.

1. Click **Export** in the nav bar.
2. Click **Browse...** and select a `.blf` file.
3. Choose your **Timestamp Time Zone** and output **Format**.
4. Click **Export** — the file downloads automatically when ready.

![Export](images/logExport.png)

---

## 4. Customizing the Dashboard

Widgets are the individual data panels on the dashboard grid. The layout is fully customizable and **saved automatically to local storage** between sessions.

### Adding Widgets

**Right-click** on any empty area of the dashboard grid to open the context menu:

- **Add Base Widget** — a blank container (not for use right now) 
- **Add Chart Widget** — a time-series line chart powered by uPlot  
- **Clear All Widgets** — removes everything (prompts for confirmation)

New widgets are placed at your cursor position on the grid.

![New Widget](images/contextMenu.png)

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

![Context Menu](images/graph_contextmenu.png)

### Configuring Signals (Chart Widget)

1. Right-click the widget → **Configure Signals**.  
2. The signal configuration panel replaces the chart content.  
3. Browse the **Signal Tree** — signals are organized hierarchically by CAN message/node. Optionally, enter a signal name in the search bar to filter the tree. 
4. Click a signal to add it; click the `×` on an active tag to remove it.  
5. Click **Done** to save and return to the chart.

> [!NOTE]
> Signals only appear in the tree after a DBC has been loaded and a data source has been connected.

![Signal Picker](images/signalManager.png)

### Layout Persistence

The dashboard layout (widget positions, sizes, and signal configurations) is **saved automatically** to your browser's local storage. Your setup will persist even after refreshing the page or restarting the browser on the same computer.

---

## 5. Chart Widget

The Chart Widget renders time-series data for one or more signals using uPlot (a high-performance canvas chart).

| Scenario | Behavior |
| :---- | :---- |
| **Live mode** | Scrolling window of the last N seconds (set by Live Buffer Window) |
| **Log mode** | Chart scrubs forward in time as playback progresses |

If no signals are configured, the widget shows an empty state with a **Configure** button.

---

## 6. Troubleshooting

| Problem | Check |
| :---- | :---- |
| DAQ connection | Verify the DAQ IP/port. Ensure you are on the same network as the DAQ. |
| Signal tree is empty | Confirm a DBC is selected in the File Manager. |
| Chart shows no data | Verify signals are assigned in the widget config and that the DBC is loaded. |
| Export fails | Ensure the `.blf` file matches the active DBC. |

