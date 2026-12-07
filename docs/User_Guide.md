# Simple32 Gold – Browser Edition: User Guide

Simple32 Gold for the SCS PTC · © Paul Harrison DJ0CU

## 1. What Simple32 Gold is

Simple32 Gold is a terminal program for the SCS PTC modems (PTC-II, IIe, IIex, IIpro, IIusb, IIIusb and the first-generation PTC). It handles Pactor, Amtor, RTTY and CW, plus file transfer, beacons, scanning, Packet Radio, Digital SSTV and Winlink mail over Pactor.

The browser edition is a single file, **Simple32.html**. There is nothing to install: you open the file in your web browser, connect the PTC with its USB or serial cable, and start working. It talks to other stations running Simple32 for Windows, and it can read the files of the Windows version.

### What you need

- A PC (Windows, Linux or a Mac) with **Google Chrome** or **Microsoft Edge**. These browsers can talk to a serial port; Firefox and Safari cannot.
- An SCS PTC, connected by USB or a serial port. A USB PTC appears as "USB Serial Port".
- Your **Simple32 licence** (CALL.lic or the licence text from the e-mail). Without a licence the program works fully, with a reminder now and then and a restart after about an hour.

## 2. Getting started

### Opening the program

Double-click **Simple32.html**, or drag it into a Chrome or Edge window. You can keep a shortcut to it on the desktop. Your settings, macros, logbook and licence are remembered by the browser, so open the file in the same browser every time.

### The Configuration Wizard

The first time Simple32 starts, the **Configuration Wizard** opens. It has seven steps:

1. **Welcome.**
2. **Overview** of what the wizard sets up.
3. **Communications:** the baud rate (leave it on *Automatic*) and the PTC model. *Find automatically* connects to the PTC straight away.
4. **Time:** shows local time, GMT and the difference. These come from your PC's clock, including summer time, so nothing needs entering.
5. **Call sign:** your call. If the PTC is connected, Simple32 can also store it in the PTC (MYcall).
6. **Directories:** choose a folder. Simple32 makes a *Simple32* folder there with BINRX, BINTX, LogBook, Call_Logs, BroadcastRX and BBSBoxDir, and keeps its files in it.
7. **Finish.**

You can run the wizard again at any time from **Functions → Configuration Wizard**.

![The Configuration Wizard, step 1](images/wizard.png)

> The folder only works in Chrome or Edge on a PC. Chrome asks once per session before Simple32 may write to it; this happens automatically when you click *PTC connect*. Without a folder, received files go to your Downloads folder instead.

### Connecting the PTC

1. Switch on the PTC and connect it to the PC.
2. Click **PTC connect** (the first button on the button bar).
3. Chrome shows a list of serial ports. Choose the PTC and click *Connect*.

Simple32 finds the baud rate by itself (it tries 38400, 19200, 57600, 115200 and 9600), switches the PTC to terminal mode 4, reads your call from the PTC and runs your startup commands (WWSStart.dat). The status bar then shows *PTC: … baud* and your call.

Click **PTC connect** again to disconnect.

![The main screen during a Pactor QSO: receive window at the top, echo in the middle, transmit window at the bottom](images/main.png)

## 3. The main screen

### Screen layout

The screen is divided like the Windows Simple32:

| Part | What it shows |
|---|---|
| **Menu bar** | Functions, Edit, Options, Commands, Macros, Help |
| **Button bar** | The main functions with their pictures and function keys |
| **Receive window** | Everything received from the other station, plus PTC messages |
| **Echo window** | What has actually been transmitted (the PTC's echo) |
| **Transmit window** | What you type – every character goes straight to the PTC |
| **Status bar** | PTC connection, your call, remote call, name, mode, link state, direction |

**The dividers** between the windows can be dragged with the mouse. Double-click a divider to reset it, or use **Options → Reset screen divisions**. The windows keep their proportions when you resize the browser window.

**2/3 Scr** on the lower bar switches between three windows and two (receive and echo together).

The divider above the echo window shows your licence status, and in the demo a bar that fills up over the session.

### The button bar

| Button | Key | What it does |
|---|---|---|
| PTC connect | – | Connect or disconnect the PTC |
| PAC-TOR | F2 | Pactor mode (standby, ready for a call) |
| AM-TOR | F3 | Amtor mode |
| RTTY RX | F4 | RTTY receive |
| RTTY TX | F5 | RTTY transmit |
| CW | F6 | CW mode |
| QRT (knife) | F7 | Close the link with the remote station |
| Call (phone) | F8 | Open the Call Manager |
| Over (arrows) | F9 | Change transmission direction |
| BTU | Alt+U | Send BTU and change over |
| BTU + C/S | Alt+L | Send BTU with your call and change over |
| MY/HIS | Shift+F5 | Send your call and the remote call, no changeover |
| Fonts / Colours | – | Font and screen colours |
| Beacon | – | Beacon window |
| SSTV | – | Digital SSTV broadcast |
| Packet | – | Packet Radio |
| Scan | – | Scan Manager (right-click: start or stop scanning) |

![The button bar](images/buttonbar.png)

A button with the current mode is shown in green. Hover over any button to see what it does. If you prefer words to pictures, switch off **Options → Pictures on the buttons**.

### The lower button bar

**2/3 Scr**, **Clr RX** (clear receive), **Clr TX** (clear transmit), **Force Disc** (hard disconnect), **Cmd** (send a PTC command), **Fixed** (fixed texts), **Macros**, **Logb.** (logbook), **Binary send**, **ASCII send** and **CQ** (start or stop the automatic CQ call). The clock on the right shows local time and UTC.

![The lower button bar](images/lowerbar.png)

## 4. Operating

### Calling a station (Pactor or Amtor)

1. Press **F8** or click **Call** to open the Call Manager.
2. Type the call under *Manual call*, choose *Normal*, *Robust* or *Long path*, and click **Call**.

When the link is up, the status bar shows the remote call, and in Pactor a logbook entry is made automatically. If you have worked the station before, Simple32 shows the date of the last QSO and the operator's name.

**F9** changes the direction. **F7** ends the link; **Force Disc** breaks it at once.

### Typing

Every character you type in the transmit window goes straight to the PTC, just as in the Windows version.

- **Word out** (Options) sends whole words instead of single letters, so you can correct a word before it goes out.
- **German umlauts** (Options) converts ä, ö, ü and ß for the PTC.
- **TX Screen Wordwrap** (Options) wraps long lines in the transmit window.

### RTTY and CW

**F4** switches to RTTY receive, **F5** to RTTY transmit, **F6** to CW. **F7** ends transmission and returns to standby.

### Commands menu

- **BTU** (Alt+U), **BTU + Calls** (Alt+L), **My His call** (Shift+F5), **Change over** (F9).
- **Send time local**, **Send time GMT**, **Send date**.
- **PTC command…** sends any command to the PTC's command prompt.

### Edit menu

Send clipboard (Ctrl+F2), Copy (Ctrl+F3), Copy and send (Ctrl+F4), Paste (Ctrl+F5), Paste and send, the clear commands (Shift+F6, Shift+F7, Shift+F11), and **Edit / Run WWSStart.dat**, your list of PTC commands that is sent each time the PTC is connected. Keep the line *t 4* in it: Simple32 needs the PTC's terminal mode 4.

## 5. Macros, fixed texts and CQ

### Macros

**Macros → Edit Macros** holds ten macros. **Alt+1 … Alt+0** sends them. These special characters are replaced when a macro is sent:

| Character | Replaced by |
|---|---|
| `*` | New line (CR LF) |
| `{` | Changeover |
| `%` | Remote call |
| `]` | Remote callsign (not shown on screen) |
| `!` | Remote operator's name |
| `$` | Time GMT |
| `[` | Local time |
| `}` | Local time (not shown on screen) |
| `?` | Date |
| `&` | QRT (end the link) |
| `+` | Ctrl-Z |

![The Macro Manager with four macros](images/macros.png)

### Automatic CQ

In the macro window, choose the macro for the CQ call and how often it repeats (in seconds). **CQ** on the lower bar, or **Macros → Start CQ call**, starts it. The CQ call stops by itself when a station connects.

### Fixed texts

**Fixed** (Ctrl+Shift+F6) opens nine fixed texts, such as your station description or QTH information. Click one to send it.

## 6. Logbook

**Logb.** (Shift+F8) opens the logbook. Pactor QSOs are entered automatically, with GMT start and end time, 599/599 and the frequency if you tuned with the Call Manager. You can add, change, delete and search entries, step through them, and print.

- **Enter Name** (Functions) sets the remote operator's name for the logbook.
- **Export** as ADIF (for other logging programs) or CSV (for a spreadsheet).
- If a Simple32 folder is set up, a copy of the logbook is kept as LogBook\simple32log.adi after every change.
- With **Options → Keep a text log of every QSO**, everything received and sent in each QSO is saved in Call_Logs\CALL.log.

![The logbook](images/logbook.png)

## 7. Call Manager

The Call Manager (F8) keeps a page for each station you work regularly: up to several frequencies, transceiver attributes and the transmit level. Click a frequency to tune your transceiver through the PTC (trx f), set the attributes and the level; right-click to set the frequency only. Then click **Call**. The last 13 stations worked are listed for quick access.

![The Call Manager with a station page and three frequencies](images/callmanager.png)

## 8. File transfer

### Sending a file (Binary)

Binary send (Ctrl+F8, or **Binary** on the lower bar) sends any file to the station you are connected to, in Pactor ARQ only. It uses the same Huffman/CRC protocol as Simple32 for Windows, so both versions can exchange files.

1. Connect to the station in Pactor.
2. Open **Binary send**, click **Add files…** or drag files into the window.
3. Click **Send**. Several files are sent one after another.

The window shows the progress, speed and any repeated blocks. A damaged block is repeated automatically. You can chat with the other station while the file is going: type in the chat box. **Abort** stops the transfer on both sides.

![Sending a picture with binary transfer](images/binary_send.png)

### Receiving a file

When the other station sends a file, the receive window opens by itself. Text files appear as they arrive, pictures are previewed, and the finished file is saved in the BINRX folder (or your Downloads folder). You can switch off reception with **Options → Accept binary files from the remote station**.

![The receiving station sees the picture arrive](images/binary_receive.png)

### ASCII send

ASCII send (Shift+F9) sends a plain text file as ordinary text, with or without a title line. The other station needs nothing special to receive it.

![ASCII send](images/ascii.png)

## 9. Beacon

**Functions → Beacon** (or the orange beacon button) sends short beacon texts in unproto (FEC) when you are not in a QSO.

- **Beacon texts 1 to 4**, each with its own FSKA/PSKA level, or a **BBS beacon text** instead. In the texts, `%` becomes the local time, `$` the GMT time and `!` the date.
- **Normal beacon:** sends at once and then every 1 to 60 minutes.
- **Atomic Beacon:** sends exactly on the minute marks, every 5, 7, 8, 10, 12, 15, 30 or 60 minutes, timed by an atomic time server (see below).
- **Frequency list:** up to eight frequencies in kHz that the beacon works through in turn.
- **Unproto speed and repeats**, ignore busy, and *Restart Beacon after disconnect*. The beacon never transmits during a QSO.
- **My Beacon details:** enter your locator, convert it to latitude and longitude, and click *Add to Beacon text*. This adds your position with a checksum, such as `[54.4791,11.1249]##(DJ0CU)839`.
- **Listen for other Simple32 Beacons:** beacons from other stations are checked and listed with their locator, distance and bearing, and a link to a map.

**Synchronize PTC Date and Time** sets the PTC's clock from your PC, using the atomic time correction when there is one.

![The beacon window with a position in beacon text 1 and three frequencies](images/beacon.png)

![Another station has heard the beacon: locator, distance and bearing](images/beacon_heard.png)

### Atomic Beacon

The Atomic Beacon goes out to the second, so that stations listening for it know exactly when it will come.

1. Choose an **Atomic time server**. Akamai, timeapi.io, worldtimeapi.org and Cloudflare give the time to the millisecond. *This page's web server* is only accurate to about half a second and is a last resort. If the chosen server does not answer, Simple32 tries the others.
2. Choose how often in **Every … Minutes**. 5, 10, 15, 30 and 60 minutes start on the hour. 7 and 8 minutes run from :07 or :08 to :56 in each hour and skip :00, as in Simple32 for Windows.
3. Click **Start/Stop Atomic Beacon**. Simple32 synchronises at once, and again every 30 minutes, but never in the last 90 seconds before a beacon is due. Click **Synchronize** to check the time yourself.

The line under the server shows how far your PC clock is off, for example *PC clock slow by 1.38 s – corrected (±0.01 s)*. A web page is not allowed to change the Windows clock, so Simple32 does not set it. It keeps the correction instead, and uses it for the beacon, the clock in the status bar, the logbook, the scan timers and the PTC. No administrator rights are needed. *Atomic time* next to the period shows that the correction is in use. If no server answers, the line turns red and the beacon uses the PC clock.

> The old Simple32 used NTP servers such as ptbtime1.ptb.de. A browser cannot reach NTP, so the time servers in the list are ones a web page can use. They are fed from atomic clocks too.

![The Atomic Beacon synchronised: the PC clock was 1.38 seconds slow](images/atomic_beacon.png)

## 10. Scan Manager

The Scan Manager (**Scan**, or Functions → Scan Manager) uses the PTC-II's own channel scanner.

- **8 lists** of 32 channels each. Each channel has a frequency, *Sc* (scan this channel), *Ga* (HF gate channel) and a comment. You can rename the list buttons.
- **Dwell** (pause between frequencies, in tenths of a second) and **Wait** (seconds after QRT before scanning resumes) for each list.
- **Scan times:** ten timers such as 07:00-09:30. Give a channel a timer, and **Priority Ch.** marks it as a priority channel for that time.
- **Load PTC** sends the list to the PTC; **Start** and **Stop** control scanning; **Check PTC list** shows what the PTC holds; **Load list from PTC** reads it back.
- **Time Slot Management:** up to six times of day, each with a list. Click *Disabled* to make it *Active*. At each time Simple32 loads the list and starts scanning. During a QSO it waits until you disconnect.

![The Scan Manager with three channels, a scan timer and two time slots](images/scanmanager.png)

## 11. Packet Radio

**Packet** (or Functions → Packet Radio) switches the PTC into Packet Radio. While packet is on, the PTC runs in terminal mode 5 so that every frame arrives with its channel number.

- **Channel 0** is the monitor and unproto channel; **channels 1 to 9** are for connections. A connected channel turns green with the call; a channel with new text gets an orange edge.
- **Call station:** enter the call (and digipeaters, if any) and click **Connect**. A free channel is chosen automatically. **Disconnect** ends the link; clicking it twice breaks the link at once.
- Type in the text line and press Enter to send on the channel you are looking at. The program sets the PTC's input channel for you.
- The **pac:** line sends any packet command.
- **Settings:** MYcall, baud rate (300, 1200, 9600, 19200, R300, R600), monitor level and unproto destination. Click *Set in the PTC*.
- **Check CH Status**, **Send Ascii File**, **Save** (the channel's text) and **Echo**.
- **Hide** closes the window and leaves packet running. **Exit Packet** returns the PTC to normal operation. Choosing Pactor, Amtor, RTTY or CW also leaves packet automatically.

![A packet link on channel 1](images/packet.png)

> When testing, tick **Show the PTC's frame codes**. Each frame then shows its channel and type, which helps when something lands in the wrong place.

## 12. Digital SSTV

**SSTV** (or Functions → Digital SSTV Broadcast Mode) broadcasts a picture or text file to everyone listening, in unproto. Simple32 for Windows uses the same format, so both versions can receive each other's broadcasts.

### Sending

1. Click **Choose picture or text…**.
2. For a picture, choose the size (160×120 up to 640×480) and quality. Simple32 makes a progressive JPEG, which shows the whole picture blurry first and then sharpens as more of it arrives. The window shows how many blocks and characters the broadcast will take.
3. Choose the packet size, the number of broadcasts, and the unproto speed and repeats.
4. Click **Start Broadcast**. **Abort** stops it.

![Broadcasting a picture](images/sstv_send.png)

### Receiving

With *Allow Broadcast reception* ticked, the window opens by itself when a broadcast starts. The picture builds up while the block map underneath shows what has arrived (green) and what is missing (red). Blocks are kept across repeated broadcasts, so a repeat only fills the gaps. A complete file is checked, saved in BroadcastRX and listed in the window.

![Reception: the picture builds up, the block map shows received blocks in green](images/sstv_receive.png)

## 13. Winlink mail over Pactor

Simple32 can send and collect Winlink mail through a Winlink gateway (RMS) on HF. Open it with the **Mail** button, or under *Functions → Winlink Mail (Pactor)*. Reading and writing mail works without the PTC; only *Check Mail* needs it.

### Setting up

Open *Functions → Winlink settings*, or click *Gateways…* in the mail window:

- **Winlink password.** Leave it empty for your very first connection. Winlink then creates your account and sends your password as a message to your inbox. Enter it here before the next connection: from then on the gateway asks for it every time.
- **Locator**, for example JO54NL.
- **Gateways:** the callsign of each Pactor gateway (usually ending in -10), its dial frequency in kHz and a note. You find gateways near you on the RMS map at winlink.org.
- **Switch the transceiver**: when ticked, Simple32 sets your radio to the gateway's frequency through the PTC before calling.

### Writing a message

Click *New message*. Fill in **To** and, if you like, **CC**: a callsign goes to that station's Winlink mailbox, an e-mail address goes out to the Internet. Separate several addresses with commas. Add a **Subject**, the text and any **attachments** – keep them small, Pactor is slow. Then:

- **Send via HF later** puts the message in the outbox. It goes with the next *Check Mail*.
- **Send via HF now** puts it in the outbox and connects to the gateway straight away.

### Collecting mail

Choose the gateway and click **Check Mail**. Simple32 switches the PTC into hostmode, calls the gateway on Pactor, logs in, sends the outbox, collects new mail and disconnects. Then it returns the PTC to its normal mode. The status line and the receive window show each step; **Stop** ends the session at any time.

![The Winlink mail window: mail list, message and attachments](images/winlink_mail.png)

### The mail list

*New mails*, *All Mail* and *Last 5 days* filter the list; *Search for* and *Filter Sender* narrow it further. *Inbox Active* switches between the inbox and the archive; *Outbox* and *Sent* show your own messages. Under the list: **Reply**, **Reply All**, **Forward**, **Save As** for the attachment chosen in the box next to it, **Decrypt**, **Archive** and **Delete**.

### Encryption

Encrypted messages are not allowed on amateur radio, so encryption is switched off. If you use Winlink in a non-amateur service (marine or commercial), tick *Non-amateur service* in the Winlink settings. The composer then offers **Auto encrypt before sending** (the subject gets *#Secure#* and the receiving Simple32 opens it by itself) and **Encrypt using password** (the receiver clicks *Decrypt* and enters the password). Both are compatible with Simple32 for Windows.

## 14. Spell checker

All three parts can be switched on or off in the Options menu:

- **Auto correct:** a list of common typing mistakes and their corrections (your wwsauto.txt). The word is corrected when you press space or Enter; the PTC receives backspaces and the right word.
- **Simple spell:** while you type, matching words from your own word list, your logbook calls and names appear above the transmit window. **Tab** inserts the first one.

![Simple spell suggests a word while you type](images/spell_suggest.png)
- **Underline mistakes:** the browser's dictionary underlines spelling mistakes in English or German. A right-click correction is also sent to the PTC.

**Functions → Spell checker** opens the look-up window, where you can find a word by sound (Soundex) and similarity, and edit both word lists. **Edit → Add highlighted word to Simple spell** adds a word you have selected.

![The spell checker window](images/spellchecker.png)

## 15. Appearance, fonts and zoom

- **Options → Appearance:** *follow Windows*, *light* (the classic pale yellow screens) or *dark*.
- **Options → Screen colours…** sets the background and text colours. Light and dark keep their own colours.
- **Options → Fonts…** sets the font and size for the receive, echo and transmit windows.
- **Zoom:** Options → Zoom in / Zoom out, or **Ctrl+Alt+↑ / ↓**. Chrome's own Ctrl + / Ctrl − and Ctrl + mouse wheel also work. Everything grows together, and the zoom is remembered.

![The dark appearance](images/dark.png)

## 16. Bringing over your Simple32 for Windows files

**Functions → Import Simple32 files…** reads the files from your Windows Simple32 directory. Select several files at once:

| File | What it brings over |
|---|---|
| wwsmacro.dat | Your macros |
| Fixed1.txt … Fixed9.txt, Button.txt | Fixed texts and their button names |
| wwlog.log | Your logbook |
| QRG.mdb | Call Manager stations and frequencies |
| Last13Calls.txt | Last calls worked |
| WWSStart.dat | Startup commands |
| Beacon.ini | Beacon settings |
| ScanParameters.Dat, ScanTimers.Dat, ScanListButtonCaption.txt | Scan Manager lists, timers and names |
| wwsauto.txt, SimpleABC.txt | Auto correct list and Simple spell words |
| CALL.lic | Your licence |

![The import window after reading the Windows files](images/import.png)

## 17. Licence

Licences are issued by Paul Harrison, DJ0CU, on an ad hoc basis. Contact him at dj0cu@yahoo.com for instructions, and don't send any money before you have heard back.

Open **Help → Licence…**. There are two ways to enter your licence:

- **Load licence file (CALL.lic)…** – the file from the e-mail or the web site. Licence files for Simple32 for Windows also work.
- **Paste the licence from the e-mail** – copy the five lines starting *Simple32 Gold licence* (or the *Serial Nr*) into the box and click **Use pasted licence**.

The licence belongs to the call programmed in your PTC, so connect the PTC first. Once accepted, the divider bar shows *Licensed to* your call and name, and the licence is remembered.

![The licence window after a licence has been accepted](images/licence.png)

## 18. Keyboard shortcuts

| Key | Function |
|---|---|
| F2 / F3 | Pactor / Amtor |
| F4 / F5 | RTTY receive / RTTY transmit |
| F6 | CW |
| F7 | QRT (disconnect) |
| F8 | Call Manager |
| F9 | Change over |
| Alt+U | BTU |
| Alt+L | BTU + calls |
| Shift+F5 | My/His call |
| Alt+1 … Alt+0 | Macros 1 to 10 |
| Ctrl+F2 | Send clipboard |
| Ctrl+F3 / Ctrl+F4 / Ctrl+F5 | Copy / Copy and send / Paste |
| Shift+F6 / Shift+F7 / Shift+F11 | Clear transmit / receive / echo |
| Shift+F8 | Logbook |
| Ctrl+F8 | Binary send |
| Shift+F9 | ASCII send |
| Ctrl+Shift+F6 | Fixed texts |
| Ctrl+Alt+↑ / ↓ | Zoom in / out |
| Tab | Insert the suggested word (Simple spell) |

## 19. Questions and problems

**"This browser has no Web Serial."** Use Chrome or Edge on a PC. Firefox and Safari cannot talk to a serial port.

**The PTC isn't found.** Check that it is switched on and that no other program (for example an old Simple32 for Windows) is using the port. Try a fixed baud rate under Functions → Transceiver/Com port settings.

**The PTC port isn't in Chrome's list.** For a USB PTC, the FTDI USB driver must be installed in Windows. Unplug and replug the cable, then try again.

**My settings or logbook have gone.** They are stored by the browser. Use the same browser and the same Simple32.html file each time; clearing the browser's data also clears them. Export your logbook now and then, or set up the Simple32 folder so a copy is kept automatically.

**The licence is not accepted.** The licence must belong to the call programmed in the PTC. Connect the PTC first, then load or paste the licence. When pasting, copy all five lines, including the long *Signature* line.

**Received files don't appear in the Simple32 folder.** Chrome asks for permission to use the folder once per session. Click *PTC connect* or open Functions → Simple32 folder and click *Allow access again*.

**The other station doesn't receive my binary file.** Binary transfer works only in Pactor ARQ, and the other station must accept files (Options → Accept binary files from the remote station).

---

73 and good luck on the bands – the Simple32 Gold team, DJ0CU
