# Air Curve Converter Plugin – User Guide

## 1. Installation

1. Go to the latest release page  
   <https://github.com/Foahh/margrete-air-curve-converter/releases/latest>  
   and download `air_curve_conv-*-release.zip`.

2. Extract the archive and you will get:

   ```text
   air_curve_conv.ini
   air_curve_conv.dll
   ```

   Copy **both files** into the `plugins/` folder inside the **Margrete root directory**.

3. Launch Margrete → `Extensions` → `Manage Extensions`  
   In the extension manager tick `air_curve_conv.dll`, then click `Confirm`.

---

## 2. Quick Start

1. In Margrete open `Extensions` → `Air Curve Converter`.  
2. Use the main Air Curve Converter window to edit curves:  
   * **Commit** – write only the currently selected curve(s) to the chart.  
   * **Commit All** – write every curve in one go.

---

## 3. UI Overview

[Air Curve Converter UI](global/ui.png)

### 3.1 Import Config

| Option           | Description                                             |
| ---------------- | ------------------------------------------------------- |
| **Width**        | Width of the imported note                              |
| **TIL**          | Timeline (the til the note belongs to)                  |
| **Import *.aff** | Choose an `*.aff` file to import (drag-and-drop works)  |
| **Append**       | Enable append mode (import will be added, not replaced) |

### 3.2 Convert Config

| Option       | Description                                                                                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| **Division** | Timing grid snapping, default 384 → notes snap to 1/384 beat                                                                    |
| **Easing**   | Select shape of curve                                                                                                           |
| **x Offset** | Global horizontal offset                                                                                                        |
| **y Offset** | Global vertical offset (refer to the [Front View](https://umgr.inonote.jp/en/margrete/userfuls/front-view))  Note: `1.0` = `10` |
| **Clamp**    | Keep notes inside the playfield boundaries                                                                                      |

### 3.3 Select Notes

* Select the note you want to edit.  
* Then use **Select Controls** to pick control points, or **Edit Note** to change its properties.

| Button         | Function              |
| -------------- | --------------------- |
| `+`            | Create a new note     |
| `-`            | Delete selected note  |
| `Clear`        | Remove all note       |
| **Commit**     | Convert selected note |
| **Commit All** | Convert all note      |

> [!IMPORTANT]  
> A curve needs at least **2 control points** to be converted.

### 3.4 Select Controls

| Button | Function                         |
| ------ | -------------------------------- |
| `+`    | Add a control point              |
| `-`    | Delete selected control point(s) |
| `Sort` | Sort all control points by time  |

> [!IMPORTANT]  
> Control points **must be ordered by time**, otherwise conversion will fail.

### 3.5 Edit Note

| Field         | Description  |
| ------------- | ------------ |
| **Width**     | Note width   |
| **TIL**       | Timeline     |
| **Note Type** | Type of note |

### 3.6 Edit Control

| Field  | Description                                                           |
| ------ | --------------------------------------------------------------------- |
| **t**  | Time (1 beat = 480 ticks); value on the right shows grid-snapped time |
| **x**  | Horizontal position                                                   |
| **eX** | Horizontal easing mode                                                |
| **y**  | Vertical position                                                     |
| **eY** | Vertical easing mode                                                  |

---

## 4. Importing *.aff Files

`*.aff` is the chart format used by **Arcaea**.  
Air Curve Converter can import these files, leveraging the community editor **ArcCreate**.  
Sample files are bundled in `aff/` inside the release zip.

### 4.1 Tools Needed

1. Download **ArcCreate**  
   GitHub page: <https://github.com/Arcthesia/ArcCreate>  
2. Extract the archive and run `ArcCreate.exe`.

### 4.2 Quick Walk-through

1. Open the sample project  
   1. Menu `File → Open`  
   2. Select `aff/project.arcproj` and confirm.

2. Set up the grid  
   1. On the right panel click ⚙ **Settings**  
   2. Scroll to **Grid**  
   3. Copy all contents of `aff/grid.lua` and paste into the input box  
   4. Untick "Use default" to enable it  
   5. Save or apply.

   ![Grid settings](en/arc-grid.png)

3. Verify the grid  
   1. In the left 🖊 **Toolbox** enable "Show Grid"; in "Palette" choose "Arc"  
   2. Click any blank area in the "Gameplay". If it matches the gray grid below, the grid is correct.

   ![Grid check](en/arc-grid-check.png)

4. (Optional) Draw smoother arcs  
   1. On the right panel click 🏳 **Events**  
   2. Select the time group **Smooth (1)**. Arcs inside this group will look smoother (unrelated to "Import into Margrete").

> [!NOTE]  
> When importing `*.aff`, only the first BPM is used. Please avoid multiple BPMs in one chart.

### 4.3 Tips

* In Arcaea, a full circle is usually made of **four arcs** repeated in order:  
  `siso → sosi → siso → sosi`

* To-be continued...

### 4.4 Import into Margrete

1. After charting in ArcCreate, save the file.  
2. Open Margrete → `Extensions → Air Curve Converter`.  
3. In **Import Config** set **Width / TIL / Append** as needed.  
4. Click `Import *.aff` or drag the saved `2.aff` into the window.  
5. Use **Commit / Commit All** to write the notes into the chart.

---

Done!  
You have successfully imported arcs from ArcCreate into Margrete.  
If anything goes wrong, please report it on GitHub Issues.
