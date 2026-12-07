# Changelog

Changes since the first public release (1.17.0).

## 1.23.0

- When the VFO is put by hand on a watched frequency that has a signal, that transmission is the selected one and the VFO does not go to the strongest signal while it lasts (and during the hold time after it).
- Window layout: the **Reset** button is on the line of the **Hold Time** slider, aligned with the **Current** buttons; the **Detection Threshold** and **Hold Time** names and values are closer to their sliders, which have the same length; the **-** and **+** buttons of the **Ignore** list line up with the **Current** buttons.
- The README says that this is a binary release only.

## 1.22.0

- New **Ignore** list for Auto watch (one list for each of VHF, UHF and Airband, saved): an editable box under Interval with **-** and **+** buttons. Click **+** to add the frequency SDR# is tuned to (the one selected in the spectrum, rounded to the step), or type a new one (MHz) and click **+** (or press Enter); pick one in the list (or type it) and click **-** to remove it. A signal within half a step (12.5 kHz on Airband, 3.125 kHz on VHF and UHF) of an ignored frequency is not watched. The list is disabled while Auto watch is not ticked.

## 1.21.0

- New **Auto watch (experimental)** tick box (off by default; VHF, UHF and Airband groups, independent for each): instead of the seven typed frequencies, any signal found in an interval is watched (up to the seven strongest) and the strongest is listened to. Ticking takes the interval from the spectrum SDR# shows; it can be adjusted in the **Interval (MHz)** boxes, one interval per group (on Airband it stays inside 118 - 137 MHz). When the interval is changed or the group selected, the spectrum and the VFO go to the middle of the interval (if it is wider than the spectrum, the spectrum starts at its lower end). Frequencies are rounded to 25 kHz (Airband) or 6.25 kHz (VHF, UHF), and the seven frequency boxes are disabled while it is ticked.

## 1.20.0

- New **Check for Updates** tick box (off by default): once a day the plugin asks GitHub for the newest release and, when there is a newer one, shows "(vX available)" next to the version, which then links to the download page. Nothing is downloaded or installed.
- If the **CTCSS DCS Squelch** plugin is installed and enabled, the tone or code it detects on the listened frequency (for example `CTCSS 88.5` or `DCS D023N`) is written after that frequency in the **Multi-Watch Listening** window.
- When SDR# starts with the plugin enabled, the Frequency Manager group chosen for the current group is selected by itself.
- The README is also available in Romanian (`README.ro.md`).
## 1.19.0

- New **Freq. Manager** list above the bottom buttons: the Frequency Manager group to select when the Multi-Watch group is selected. The list is the Group box of the Frequency Manager; **(no change)** is the default, and there is one choice per Multi-Watch group.
- After the Frequency Manager group is selected, **Show on spectrum** is switched off and on again so the entries on the spectrum follow the group.

## 1.18.0

- In the **Multi-Watch Listening** window, the frequency of a detected signal (SIGNAL) is now green: light green on a dark SDR# theme, dark green on a light one.
- The version number in the plugin window is now a link to the GitHub page of the plugin.
- The README shows real renders of the plugin windows (drawn by the plugin itself with sample data) instead of mock-ups.
