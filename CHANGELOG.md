# Changelog

Changes since the first public release (1.17.0).

## 1.28.1

- **Auto gain**: your gain setting comes back when SDR# is stopped or closed while the gain is changed (before: the changed value stayed).

## 1.27.0

- CB, FRS/GMRS and dPMR446: when all the channels are unticked, they stay unticked after SDR# is restarted (before: the default channels came back).

## 1.26.4

- New group **dPMR446**: the 32 channels, 446.003125 to 446.196875 MHz in 6.25 kHz steps. At the first start channels 1, 3, 11, 16, 17, 22, 28 and 30 are ticked. The plugin only finds the signal and tunes to it; it does not decode dPMR.
- Selecting a group also sets the filter bandwidth: 6.25 kHz for dPMR446, 10 kHz for CB and Airband, 12.5 kHz for PMR446, FRS/GMRS, VHF and UHF.
- The word "experimental" is removed from the names of **Auto watch** and **Auto gain**.
- The settings are saved in `SDRSharp.config` under `plugin.ms74ro.multiwatch.*` (before: `plugin.multiwatch.*`); the settings saved by an earlier version are taken over.

## 1.25.9

- The **M1 to M4** buttons have a smaller caption, together they are as big as the **Reset** button and they are aligned to the right like the other buttons.

## 1.25.8

- **Auto gain**: the receiver gain is now lowered only when the signal overloads the receiver (its surroundings, 20 - 60 kHz on each side, are 7 dB or more over the noise floor while the signal is at least 40 dB over it, or the peak is above -10 dBFS). A strong signal with clean surroundings is left alone. While it works, the **Multi-Watch Listening** window shows a line such as `Auto gain: 9 (-3)`: the gain now and its change from your setting.
- **Ignore** (Auto watch): a whole interval can be ignored, typed as `433.05-434.79` (MHz) and added with **+**, removed with **-**, for example for the IoT devices on 433 or 868 MHz. The empty box shows how many entries are ignored in the group (`n ignored`); the text goes away when you click in the box.
- **M1 to M4**: four small buttons next to the **Detection Threshold** slider remember the **Detection Threshold** and **Hold Time** together. Right click saves the settings now set, a click brings them back, Shift + right click empties the memory. Saved on exit.

## 1.24.0

- The plugin window opens the first time at the size of its content, not as a very small window.
- Selecting a group sets the mode (AM for Airband, NFM for the others) after the VFO has moved to the group. Before, going UHF -> Airband -> UHF left the 70cm band in AM in SDR#'s Band Plan (`BandPlan.xml`) and SDR# started in AM.
- The **Multi-Watch Listening** window no longer shows a delay (about 2 seconds with the 40 CB channels) when it fills.
- The **Current** buttons are narrower and the frequency boxes one character wider.
- New **Auto gain (optimization, experimental)** tick box (off by default; only with the Airspy as the SDR# source, in its Sensitive or Linear gain mode, or the RTL-SDR with Tuner AGC off): while a transmission is listened to, the receiver gain is lowered when the receiver is overloaded by the signal (its surroundings are raised over the noise floor) and raised a little when the signal is detected but keeps dropping out; your gain setting comes back when no frequency has had a signal for the hold time, when the box is unticked, the plugin disabled or SDR# closed.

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
