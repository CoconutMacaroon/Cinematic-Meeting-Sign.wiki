_This directions are meant to be cross-platform, but I have only tested it on Windows 10_
## Clone the repo
Run `git clone https://github.com/CoconutMacaroon/Cinematic-Meeting-Sign.git`
## Modify the code
Go into the folder where the code is. For the Arduino code, you can just modify the `SerialLEDMoniter.ino` file. For the Python code, go into the edit `main.py` as you please.  For the Arduino code, just upload it to your Arduino via the [Arduino IDE](https://www.arduino.cc/en/Main/Software).
## Building/running the python.
One can simply test the Python by running `python3 main.py COMxx`. Note that depending on your setup, you might need to replace `python3` with `python` or `py`. However, if you want to 'build' it into a standalone executable (like I did) you should run (in a shell) `pyinstaller main.py`. However, if you get an error that `pyinstaller` isn't a known command, install it with `pip install pyinstaller` or `pip3 install pyinstaller`.
<br><br>Note that *nix users may need to replace `COMxx` with their *nix serial port.