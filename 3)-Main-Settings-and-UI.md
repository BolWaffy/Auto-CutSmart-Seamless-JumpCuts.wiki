
<img alt="MAIN UI-BLANK" src="https://github.com/user-attachments/assets/78719a18-206a-43ae-a0d5-f79f3971b891" align="right" height=500px>

**Location:** &nbsp; `Properties ▶ Camera Data (Green Icon) ▶ Auto CutSmart`.  

This panel contains all the main camera splitting controls for the addon.

<br clear="right">

# Core Operation Panel

This panel contains the primary controls for running and monitoring the jump cut process.

<img alt="MAIN UI- Camera Split Button" src="https://github.com/user-attachments/assets/1d4e8aa8-870c-4751-9d21-55eb99d3e982" align="right" width="50%">

### **Split Animation of: [Camera Name]**
<ul>This is the main button to start the process. When clicked, the addon will analyze the animation, create two new cameras, and add markers to your timeline.</ul>


> [!NOTE]
> This button is disabled if the selected object isn't an animated camera.

<br clear="right">

<img alt="MAIN UI-PROGRESS" src="https://github.com/user-attachments/assets/ab70fefd-538b-4136-afd8-3dc3e05f4fdc" align="right" width="50%">

### **Progress Bar**
<ul>Shows the progress of the operation. 
<br>
It will display what current stage step it's currently on, what substep it's on, the current progress completion, and the estimated time left.</ul>

> [!TIP]
> 🛑 **You can press the `Esc` key to cancel.**

<br clear="right">
<br>

<img alt="MAIN UI-COMPLETE" src="https://github.com/user-attachments/assets/248cfc17-4ed8-4f87-b56c-387cfbc74b57" align="right" width="50%">

### **Results**
<ul>After the process is complete, this area shows the number of jump cuts detected.</ul>

<br clear="right">

---

# Jump Cut Detection Dashboard

<img alt="MAIN UI-THRESHOLDS main" src="https://github.com/user-attachments/assets/25204513-c5a4-4ed3-87ba-9b3249b73d85" align="right" width="50%">

This section contains the most important settings for jump cut detection, alongside the Threshold Inspector. These values determine how much the camera must move or change before the addon registers a "jump cut."


### Location
<ul>
The minimum distance the camera must move.
</ul>

### Rotation
<ul>
The minimum angle the camera must rotate.
</ul>

### Lens
<ul>
The minimum change in focal length.
</ul>

## 🔍 Threshold Inspector

<img alt="MAIN UI-THRESHOLD INSPECTOR" src="https://github.com/user-attachments/assets/3e0521e9-8036-4488-bd9c-c9c0dc1f5855" align="right" width="50%">

The Threshold Inspector is a built-in tool that shows you exactly what your camera is doing frame-by-frame. It takes all the guesswork out of finding the perfect threshold settings.

### Results Count
<ul>Displays the total number of evaluation frames found during the analysis.</ul>

### Sync
<ul>Matches the selected frame in the frame list below to the current scene's frame.</ul>

### Show Jump Markers (Visual Only)
<ul>Shows (Ghost) markers as red lines in your Timeline and Dope Sheet so you can preview where cuts will happen <i>before</i> running the split operation.</ul>

### Filter
<ul>Filters the frame list below to show <strong>All Frames</strong>, only the detected <strong>Jumps</strong>, or only the <strong>Safe Frames</strong>.</ul>

### Frame List
<ul>Displays the evaluated frames. The left side shows the frame number. The right side tells you <i>why</i> a cut was triggered (e.g., "Location", "Rotation") or simply displays "Values within threshold" if the movement was safe.</ul>

### Run Analysis
<ul>Scans the camera's animation and populates the Frame List.</ul>

### Clear Results
<ul> Clears the Frame List.</ul>

### Visual Data Card
<ul>When you click any frame in the list, a detailed visual card appears.<br><br>
<strong>- Jump to Frame (Arrow Button): </strong> <ul>Changes the scene's frame to this frame.</ul><br>
<strong>- ASCII Bar:</strong> <ul>A dynamic data bar that graphs the camera's movement <i>(Difference)</i> against the threshold limit, showing you what properties were evaluated and their relation to the threshold limits.</ul></ul>

### Quick Action Keyframe Buttons
<ul>These buttons let you instantly fix false cuts or missed cuts with one click. <br><br>
<strong>- Split Here (Keyframe Jump):</strong> Forces a jump cut on this frame by automatically lowering your threshold limit.<br>
<strong>- Ignore (Keyframe Safe):</strong> Prevents a jump cut on this frame by automatically raising your threshold limit.</ul>

<br clear="right">


> [!TIP]
> To learn how to use this tool effectively, see [Find Thresholds Fast](./6\)-Practical-Tips-&-Troubleshooting#find-thresholds-fast).

<br clear="right">

## Advanced Camera Thresholds

<img alt="MAIN UI-THRESHOLDS more camera thresholds" src="https://github.com/user-attachments/assets/b042eaec-b11e-4c13-beb2-a2fe7f650211" align="right" width="50%">

This sub-panel contains threshold values for less common, highly specialized camera properties. You can generally ignore these unless you're working with complex sensor shifts or lens distortions.

### Shift X / Shift Y:
<ul>
Thresholds for film back shifting (sensor offset).
</ul>

### Sensor Width / Height:
<ul>
Thresholds for changes in camera sensor dimensions.
</ul>

### Fisheye / Panorama Fields:
<ul>
Thresholds for <strong>Panoramic</strong> or <strong>Fisheye</strong> perspective camera types, including FOV, Lens, and Polynomial Coefficients.
</ul>

<br clear="right">

---

# Duplicated Camera Naming

<img alt="MAIN UI-NAMING" src="https://github.com/user-attachments/assets/c5518dfa-4658-4dc3-aaee-511556522863" align="right" width="50%">

This section controls how the two new cameras are named.

### Custom Camera Name Prefix
<ul>
Sets a base name for the new cameras (e.g., <code>Shot.</code>). 
<br>
If left blank, the original camera's name will be used as the prefix.
</ul>

### Suffix Type
<ul>
Choose the style used to differentiate the two duplicate cameras:
<br>
&nbsp; &nbsp; &nbsp; &nbsp; <strong>- Number: </strong> <code>.1</code> <code>.2</code>
<br>
&nbsp; &nbsp; &nbsp; &nbsp; <strong>- Letter: </strong> <code>.A</code> <code>.B</code>
</ul>

<br clear="right">

---

# Interactive F-Curve Decimation

<img alt="MAIN UI-DECIMATION (blank)" src="https://github.com/user-attachments/assets/c4ecb854-6bc4-41e6-832e-c1ae1a299223" align="right" width="50%">

This tool simplifies the animation curves for the new cameras, making your project file smaller and easier to edit.

> [!IMPORTANT]
> ⚠️ This panel is only available if `Keep Bake Frames` is enabled in the addon preferences. See [Keep Bake Frames](./5\)-Add-on-Preferences#keep-bake-frames) for details.

<br clear="right">

<img alt="MAIN UI-DECIMATION (filled)" src="https://github.com/user-attachments/assets/a46b0741-cfb4-42c6-88a9-c3a4c80ef5d2" align="right" width="50%">

### Add Decimate Step
Adds a new simplification step. You can simplify by:

<ul>
<strong>- By Ratio: </strong> 
<ul>Removes a percentage of keyframes. For example, a factor of 0.5 removes 50% of keyframes. </ul>

<br>

<strong>- By Error Margin: </strong> 
<ul>Removes keyframes if the resulting simplified curve deviates from the original motion by more than the specified error margin.</ul>
</ul>

<br clear="right">

---

Previous Page: ← [Quick Start Guide](./2\)-Quick-Start-Guide)

Next Page: → [Custom Render Panel](./4\)-Custom-Render-Panel)