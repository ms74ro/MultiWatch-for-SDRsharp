# Multi-Watch for SDR#

A plugin for SDR# that watches several frequencies at once on the spectrum and waterfall SDR# already shows, and moves the VFO to the one that has a transmission. It works with any SDR# source whose displayed band contains the watched frequencies (Airspy, RTL-SDR, SDRplay, SpyServer).

Binary release only: the source code is not published.

This is an independent third-party plugin for SDR#. It is not made, certified or endorsed by Airspy.

Romanian version: [README.ro.md](README.ro.md).

## Screenshots

The plugin's own windows, drawn by the plugin itself with sample data (no live signal). In SDR# they follow the SDR# theme. The version number at the bottom right of the plugin window is a link to this project's page.

![The plugin window, PMR446 group](docs/images/panel-pmr.png)

![The Multi-Watch Listening window: the detected frequencies are green](docs/images/listening.png)

![The plugin window, Airband group](docs/images/panel-airband.png)

![The Airband info window](docs/images/info-airband.png)

## How it works

- Every 100 ms the plugin reads the spectrum SDR# displays (`GetSpectrumSnapshot`, the same data as the waterfall, 4096 points across the usable band).
- The noise floor is the median level of that spectrum. For each watched frequency the plugin takes the highest point within ±6.25 kHz (a 12.5 kHz channel) and compares it with the noise floor. A frequency whose level is at least **Detection Threshold** dB above the noise floor has a signal.
- The VFO moves to the first frequency with a signal and **stays there while it has a signal**. When the signal on it ends, the plugin waits **Hold Time**; if the frequency is still silent and another one has a signal, the VFO moves to the strongest of those. If none has a signal, the VFO stays where it is. If you put the VFO by hand on a watched frequency that has a signal, that transmission is the selected one and the VFO does not move to a stronger one while it lasts.
- Only the frequencies inside the displayed band can be watched. One outside it is shown as "Out of band".
- Only the signal level is detected. The plugin does not look at the mode, the modulation or the content of the transmission.

## Groups

| Group | Frequencies |
|---|---|
| **VHF**, **UHF**, **Airband** | 7 frequencies you type in for each of VHF, UHF and Airband (MHz, 5 decimals), each with a tick. **Current** copies the current VFO frequency into the box. The small **S** button left of the box (select) tunes the VFO to that frequency now, and the plugin stays on it while it has a signal, even if another frequency had a signal first. Airband is the aviation band (118 to 137 MHz, AM); selecting the Airband group switches SDR# to AM, selecting any other group switches it to NFM (change it by hand if you need another mode). Selecting a group also sets the filter bandwidth: 6.25 kHz for dPMR446, 10 kHz for CB and Airband, 12.5 kHz for PMR446, FRS/GMRS, VHF and UHF. The **i** button opens a window with the band limits and the meaning of Out of band. The UHF group takes over the frequencies saved by the old Manual group. |
| **PMR446** | The 16 PMR446 channels, 446.00625 to 446.19375 MHz in 12.5 kHz steps (channel 9 is 446.10625 MHz). Each channel has a tick, all ticked by default. |
| **dPMR446** | The 32 dPMR446 channels, 446.003125 to 446.196875 MHz in 6.25 kHz steps. Each channel has a tick; at the first start channels 1, 3, 11, 16, 17, 22, 28 and 30 are ticked. The signal is searched within ±3.125 kHz of the channel. The plugin only finds the signal and tunes to it; it does not decode dPMR. |
| **FRS/GMRS** | The 22 FRS / GMRS channels (12.5 kHz FM): channels 1 to 7 are 462.5625 to 462.7125 MHz in 25 kHz steps, channels 8 to 14 are 467.5625 to 467.7125 MHz in 25 kHz steps, channels 15 to 22 are 462.5500 to 462.7250 MHz in 25 kHz steps. Each channel has a tick; at the first start channels 1 to 7 and 15 to 22 are ticked. Channels 8 to 14 are about 5 MHz away from the others, so they only fit in the same spectrum when it is that wide (otherwise their state is **Out of band**). |
| **CB** | The 40 European CB channels, 26.965 to 27.405 MHz, 10 kHz apart (the channels 23, 24 and 25 are not in frequency order: 27.255, 27.235 and 27.245 MHz; channel 22 is 27.225 MHz). Each channel has a tick; at the first start only channels 9, 19 and 22 are ticked. The signal is searched within ±5 kHz of the channel, not ±6.25 kHz, because the channels are only 10 kHz apart. |

**Warning (PMR446 and CB):** many ticked channels, especially in the CB group (40 channels), can make SDR# lag. Tick only the channels you need; the button with a crossed square unticks all of them, and only channels 9, 19 and 22 are ticked at the first start of CB.

Only the selected group is watched. Selecting a group puts the VFO on the first ticked frequency and centres the spectrum: in VHF, UHF and Airband on the **median** of the ticked frequencies **by value**, not by the order they were typed in (with two, the higher; with three, the middle one; with four, the upper of the two middle ones; with five, the third), in PMR446 and CB on the middle of the lowest and the highest (with PMR446 and all channels ticked, 446.100 MHz). A frequency far from the centre may fall out of the displayed band. Nothing moves when no frequency is ticked or the source cannot be tuned.

## Windows

- **Mouse wheel:** when the plugin window or the status window has a vertical scroll bar, the wheel over it scrolls it, without selecting the bar first. Over a slider or a frequency box the wheel keeps changing that control.
- **Plugin window:** Main menu → Plugins → `Navigation : Multi-Watch`. It holds **Enabled**, **Force Free Tuning**, the group, the two settings, the frequencies, and a button that shows or hides the status window.
- **Multi-Watch Listening** status window (the button with the bars icon): **Listening** shows the frequency the VFO is on (in the PMR446 and CB groups: `Ch n - frequency`). Below it, one line per ticked frequency of the group with its state and its level in dB above the noise floor:
  - **SIGNAL**: has a signal (the line is bold; these lines are listed first, the one being listened to at the top, marked with `>`);
  - **Idle**: no signal;
  - **Out of band**: the frequency is outside the displayed band;
  - **Off**, **No frequency**: not ticked, or 0 MHz.

  The window scrolls vertically when it is too small for the list.

## DMR Decoder

Multi-Watch does not switch SDR#'s mode for DMR: the [DMR Decoder](https://github.com/ms74ro/Advanced-DMR-Decoder-for-SDRSharp) plugin decodes a DMR signal on the listened frequency by itself and has its own settings for the audio (for example **Voice in NFM** and **Mute DMR Idle in NFM**). Multi-Watch only reads whether that plugin is installed and enabled, and the status window shows a line when it is not (not for the CB and Airband groups, which the DMR Decoder does not decode): "DMR Decoder plugin not installed", "DMR Decoder is not enabled" or "DMR Decoder cannot be read". Nothing is shown while it is installed and enabled.

## CTCSS DCS Squelch

When the [CTCSS DCS Squelch](https://github.com/ms74ro/CTCSSDCS-for-SDRsharp) plugin is installed and enabled, the tone or code it detects on the listened frequency is written after that frequency in the status window while the signal lasts, for example `CTCSS 88.5` or `DCS D023N`. Multi-Watch only reads what that plugin detected after the VFO went to the frequency; nothing is shown when the plugin is missing or not enabled, or when it has detected nothing. Only the listened frequency shows it: the VFO is tuned to that one, and the plugin detects on the tuned signal only.

## Settings

| Setting | What it does |
|---|---|
| **Enabled** | Starts or stops watching. |
| **Force Free Tuning** | On by default. While Multi-Watch is enabled, keeps SDR#'s tuning style on Free, and restores the previous style when Multi-Watch is disabled or this is unticked. In Center style every tuning moves the centre of the spectrum, so the watched frequencies leave the band the plugin reads. Only a style this plugin changed is restored. |
| **Auto watch** | Off by default; only for the VHF, UHF and Airband groups, and independent for each of them. Instead of the seven typed frequencies, watches any signal found in an interval, up to the seven strongest, and listens to the strongest; the frequencies found are listed in the status window and are forgotten after the hold time. The seven frequency boxes are disabled while it is ticked. Ticking it takes the interval from the spectrum SDR# shows at that moment (on Airband only the part inside 118 - 137 MHz, the voice band, and the boxes accept nothing outside it; VHF and UHF have no limit); the two **Interval (MHz)** boxes (From, To) under the frequencies adjust it, and each group keeps its own. When the interval is changed or the group is selected, the plugin moves the spectrum and the VFO to the middle of the interval; when the interval is wider than the spectrum SDR# can show (it depends on the sample rate), the spectrum starts at its lower end and only that part is searched (the status window gives it). The frequency of a signal is rounded to 25 kHz on Airband (8.33 kHz channels are not told apart) and to 6.25 kHz on VHF and UHF. **Ignore (MHz)** (under the interval): frequencies Auto watch skips, for example a station that is always on; one list for each of VHF, UHF and Airband (saved). Click **+** to add the frequency SDR# is tuned to (the one selected in the spectrum, rounded to 25 kHz on Airband, 6.25 kHz on VHF and UHF), or type a new one and click **+** (or press Enter); pick one in the list (or type it) and click **-** to remove it. A signal within half a step of it (12.5 kHz on Airband, 3.125 kHz on VHF and UHF) is not watched. To ignore a whole interval (IoT devices on 433 or 868 MHz, for example) type it as `433.05-434.79` and click **+**; it is removed the same way. While the box is empty and not in use it shows how many entries (frequencies or intervals) are ignored in the group (`n ignored`); the text goes away when you click in the box. The box and the buttons are disabled while Auto watch is not ticked. || | The frequencies to watch (see above). |
| **Group** | The frequencies to watch (see above). |
| **Detection Threshold** | 3 to 30 dB above the noise floor, default 9 dB. Lower is more sensitive but noise may trigger it. The reset button (circular arrow, in the column of the **Current** buttons) restores this and Hold Time to their defaults. |
| **Freq. Manager** | The Frequency Manager group to select when this Multi-Watch group is selected. The list is the Group box of SDR#'s Frequency Manager (read again each time it is opened); **(no change)**, the default, leaves the Frequency Manager as it is. Each Multi-Watch group keeps its own choice, saved under `plugin.multiwatch.frequencyManagerGroup.*`. If **Show on spectrum** is ticked in the Frequency Manager, Multi-Watch ticks it off and on again after the group change, so the entries on the spectrum follow the group. It stays unused (**Frequency Manager not found**) if the Frequency Manager cannot be found in SDR#. When SDR# starts with the plugin enabled, the group chosen for the current Multi-Watch group is selected in the Frequency Manager by itself (tried again for up to 10 seconds while the Frequency Manager is not ready). |
| **Auto gain (optimization)** | Off by default; available only when the SDR# source is the Airspy in its Sensitive or Linear gain mode (the single Gain slider) or the RTL-SDR with Tuner AGC off (the RF Gain slider), otherwise greyed. While a transmission is listened to: when the receiver is overloaded by the signal (the receiver close to the transmitter: the surroundings of the signal, 20 - 60 kHz on each side, are 7 dB or more over the noise floor while the signal is at least 40 dB over it, or the peak is above -10 dBFS) the gain is lowered one step every half second until it is not, while a strong signal that leaves its surroundings clean is left alone, and when the signal is detected but keeps dropping out (3 drop-outs within 4 seconds) the gain is raised one step at a time, at most 5 steps above your setting and never while the signal is too strong. When no frequency has had a signal for the **Hold Time**, your gain setting comes back (also when the box is unticked, the plugin disabled or SDR# closed). A gain you move by hand while it is changed becomes your setting. While it works, the **Multi-Watch Listening** window shows a line `Auto gain: 9 (-3)`: the gain now and its change from your setting. |
| **Check for Updates** | Off by default. Once a day the plugin asks GitHub (github.com/ms74ro) for the newest release and, if there is a newer one, shows "(vX available)" next to the version number, which then links to the download page. Nothing is downloaded or installed. The check sends a web request from your computer, which is why it is off by default. |
| **Hold Time** | 100 to 5000 ms, default 1500 ms. How long the listened frequency may be silent before the VFO moves to another one. |
| **M1 to M4** | Four small buttons next to the Detection Threshold slider, memories for the **Detection Threshold** and the **Hold Time** together. Right click saves the two settings now set; a click brings the saved ones back; Shift + right click empties the memory. A memory still empty is dimmed and does nothing on a click; the tooltip shows what a memory holds. Saved on exit. |
| **Freq 1 to 7 (MHz)** | The frequencies of the VHF, UHF or Airband group, with a tick each. |
| **Ch 1 to 16 / 22 / 32 / 40** | The PMR446, FRS / GMRS, dPMR446 or CB channels, with a tick each. The button with a crossed square, right of the status window button, unticks all of them (it is shown in these channel groups only). |

The settings are saved in `SDRSharp.config` under `plugin.ms74ro.multiwatch.*` when SDR# closes (settings saved by an earlier version under `plugin.multiwatch.*` are taken over).

## Installation

1. Close SDR#.
2. Extract the zip of the latest release and copy the `ms74ro.MultiWatch` folder into the `Plugins` folder of your SDR# installation (only `SDRSharp.MultiWatch.dll` is needed to run the plugin).
3. Start SDR#: the plugin is in the **Plugins** menu as **Multi-Watch**. Tick **Enabled** in its window to start watching.

## Legal notice

Listening to radio communications may be regulated. Check the rules that apply where you live. This plugin is provided "as is", without warranty of any kind. You use it at your own risk and are responsible for following the laws that apply where you live. The author is not responsible for how it is used, including any illegal use, or for any damage or loss that results from using it.
