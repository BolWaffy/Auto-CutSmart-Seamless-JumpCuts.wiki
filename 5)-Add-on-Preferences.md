<img alt="Preferences-BLANK" src="https://github.com/user-attachments/assets/7ba169c5-0b87-4de1-8eae-cee4dd9f43a5" align="right" width="50%">


**Location:** &nbsp; `Edit ‣ Preferences ‣ Add-ons ‣ Auto CutSmart - Seamless JumpCuts`

Here, you can control the addon's global settings, adjust UI elements, and manage performance profiles.

<br clear="right">

---
# Misc Options Tab:

<img alt="Preferences-Misc BLANK" src="https://github.com/user-attachments/assets/a3e64199-62f4-415c-8bd6-d0baac96663f" align="right" width="50%">

The **MISC** tab covers the add-on's core functionality, scene interaction, and progress bar learning options.

<br clear="right">

## 1. Miscellaneous Options

These options control how the add-on interacts with your scene and the resulting animation data.

### Set Scene Motionblur Keyframes:

<img alt="Compare with Viewport" src="https://github.com/user-attachments/assets/2fc1b2a4-580d-49b1-9583-b6bb46c8efef" align="right" width=50%>

<ul>Helps prevent motion blur artifacts from other objects in the scene during a jump cut. (Requires Blender 4.2+ for Eevee).</ul>

> [!IMPORTANT]
> When rendering using the **Cycles** render engine, there are a few caveats. See [Custom Render Panel](./4\)-Custom-Render-Panel) for details.

<br clear="right">


### Keep Bake Frames:

<ul>
Controls how the animation data is stored on the new duplicate cameras.<br><br>
<strong>- Enabled: </strong> 
<ul>Keeps all keyframes on the new cameras, allowing you to edit them later. This also enables the <strong>F-Curve Decimation</strong> tool (see section 3).</ul>
<strong>- Disabled (Recommended):</strong> 
<ul>Converts keyframes to <strong>samples</strong>. This optimizes the animation data, reducing file size and improving performance, but you can no longer edit the keyframes on the new cameras.</ul>
</ul>

> [!TIP]
> It is highly recommended to **disable** this option for file size and performance optimization, unless you specifically need to edit the duplicate cameras' animation later.

<img alt="TIMELINE Keyframes" src="https://github.com/user-attachments/assets/c1cbbe58-d02b-49b1-a569-d62c0da7ff93" align="top">

### Copy Child Hierarchy:

<ul> If your camera has other objects parented to it (like lights or empties), this option ensures they are also copied to the new cameras.</ul>

> [!NOTE]
> The duplicate process uses linked object data where possible, helping to keep the overall file size optimized.

<br clear="right">

---

## 2. Stage Weights (Learning)

<img alt="Preferences-Misc STAGE WEIGHTS 2" src="https://github.com/user-attachments/assets/0a183c4a-5b22-4132-bee0-6ec8f6438b06" align="right" width="50%">

The add-on learns from past runs to make the progress bar more accurate.

### Keep Learning:

<ul>Allows the add-on to save data to improve future time estimates.</ul>

> [!NOTE]
> This feature requires several runs on different scene types to generate accurate estimates.

### Max Run History:

<ul>Sets a limit on how many past runs the profiler can store. A value of $0$ stores an unlimited number of runs.</ul>

### Use Default Progress Calculation Weights:

<ul>Forces the add-on to ignore the learned coefficients and use the original, built-in weights for progress bar calculations.</ul>

### Reset Learning Data:

<ul>Deletes all saved data. You can use this if the progress bar becomes inaccurate.</ul>

> [!CAUTION]
> This action is **permanent**.

<br clear="right">

---

## 3. Stage Buffering (Performance)

<img alt="Preferences-Misc BUFFER" src="https://github.com/user-attachments/assets/42c6c0b4-84bf-4641-bf3e-49399bd1f8fc" align="right" width="50%">


The add-on processes your animation in small chunks to prevent Blender from freezing or crashing.<br>
See [The 10-Stage Process](./7\)-How-The-Split-Works#the-10-stage-process) for further information about **buffering**.

### Stage # Buffer:

Controls the size of these chunks, determined by various factors such as frames, timeline markers, f-curves, segments, and keyframes, depending on the stage.

* **Minimum (0):** Disables buffering for that specific stage, running it all at once.
* **Smaller Values:** Reduces the chance of freezing but increases total run time.
* **Larger Values:** Decreases total run time but may reduce stability on complex scenes.

> [!IMPORTANT]
> If you experience Blender freezing or crashing during the split, **reduce** these buffer values. Start with small, non-zero numbers like `1` or `10`.

---

# Inspector Dashboard Tab:

<img alt="Preferences-Inspector Dashboard BLANK" src="https://github.com/user-attachments/assets/4e630d6d-f8ab-4171-a59e-04391c6a2eea" align="right" width="50%">

The **INSPECTOR DASHBOARD** tab allows you to customize the visual data bar and behavior of the **Threshold Inspector** (located in the Camera Properties). 

### Text Position:
<ul>Choose where the numbers (Camera Movement vs. Threshold Limit) appear next to the visual data bar: <strong>Inline</strong>, <strong>Above</strong>, or <strong>Below</strong>.</ul>

### Visual Bar Mode:
<ul>Changes how the data bar graphs your camera's movement: <br><br>
<strong>- Standard (0 to Threshold):</strong> The bar fills up left-to-right until it hits the threshold limit. <br><br>
<strong>- Fixed Range:</strong> The bar represents a set number scale (e.g., 0 to 10), and the threshold limit moves inside it. <br><br>
<strong>- Percentage Split:</strong> The threshold limit stays locked in the middle of the UI (e.g., at 60%). The left side shows safe movement, and any overflow goes to the right side.</ul>

### Quick Key Margin:
<ul>When you click the "Split Here" or "Ignore" buttons, the add-on adds a tiny extra buffer to the new threshold to make sure the cut works perfectly. This setting controls the size of that buffer (e.g., a 5% margin ensures the new limit safely clears the frame's exact movement).</ul>

---

# Debug Options Tab
The **DEBUG** tab contains settings for verbose logging, error management, and tools useful for development and troubleshooting.

## 1. Debug Options

<img alt="Preferences-Debug BLANK" src="https://github.com/user-attachments/assets/8130dcbd-4151-4302-bc02-09b94ea780f2" align="right" width="50%">


### FATAL Error Reporting:
<ul>If the add-on crashes, a window will prompt you to submit a bug report to the add-on's GitHub issue tracker. <br>
See <a href="./8)-Appendix-Developer-&-Debug#sending-diagnostic-reports">Sending Diagnostic Reports</a> for more information on <strong>Error Reporting</strong>.</ul>

<br clear="right">

## 2. Log Print Options

<img alt="Preferences-Debug REPRINT LOG" src="https://github.com/user-attachments/assets/bf2d1158-03cb-41f6-9c87-1357b8152076" align="right" width="50%">


### Log Print Method:  

<ul>Choose where to display the debug information.</ul>

* **Info Panel:** &nbsp; Logs appear in Blender's Info Editor.
* **Console: _(recommended)_** &nbsp; Logs appear in the system's console window.

### Reprint Stored Logs:
<ul>Reprints the logs stored from the start of the last <strong>camera split</strong> operation based on your Verbosity Levels.</ul>

> [!NOTE]
> See [Developer Secret Mode](./8\)-Appendix-Developer-&-Debug#developer-secret-mode) for more information of Debug Logging

---

Previous Page: ← [Custom Render Panel](./4\)-Custom-Render-Panel)

Next Page: → [Practical Tips & Troubleshooting](./6\)-Practical-Tips-&-Troubleshooting)