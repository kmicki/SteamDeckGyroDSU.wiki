### Configuring Cemu (version 1.*)

1. Download [Cemu](https://cemu.info/) and extract files.
2. Download [cemuhook](https://cemuhook.sshnuke.net/) and extract files to Cemu folder.
3. Run Cemu at least once.
4. If the server and Cemu are both running on Deck, the motion source should be selectable in Options -> Gamepad Motion Source -> DSU1 -> By Slot.
5. Make sure that in _Input settings_ in Cemu _WiiU Gamepad_ is selected as an emulated controller.
6. If Cemu is running on a separate PC, open cemuhook.ini file and insert IP of the Deck under \[Input\] section as _serverIP_ similar to below:
<pre>
[Graphics]
ignorePrecompiledShaderCache = false
[CPU]
customTimerMode = QPC
customTimerMultiplier = 1
[Input]
motionSource = DSU1
<b>serverIP = X.X.X.X</b>
[Debug]
mmTimerAccuracy = 1ms
</pre>
where **X.X.X.X** is Deck's IP.
