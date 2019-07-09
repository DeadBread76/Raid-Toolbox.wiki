# THIS IS HIGHLY EXPERIMENTAL

### I can't guarantee RTB will work on Termux perfectly, If you have issues submit them and i'll try to fix it.

**I Recommend using 0.3.8 For Termux, until the bugs have been fixed.**


To run RTB on Android, you will need [Termux](https://play.google.com/store/apps/details?id=com.termux), I also highly recommend [Hacker's Keyboard](https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard) to use RTB.


When You first start Termux, Ensure you have access to the root-repo by typing: `pkg install root-repo`

Once that is done, install Python by typing `pkg install python`, and then install git with `pkg install git`.

Once all is installed, type: `git clone https://github.com/DeadBread76/Raid-Toolbox.git` and wait for RTB to download.

Next, Install nano with `pkg install nano`, and then type: `cd Raid-Toolbox`

Now with nano, type `nano config.py` and edit the termuxmode value to `1`.

Now save the file by pressing `ctrl` + `X` followed by `y` and enter.

Next, install [these requirements](https://gist.githubusercontent.com/DeadBread76/813ee6d5c9663f68caee04810b20b669/raw/65e16c67c1796b4be099aed73621d42f1b039510/termux_requirements.txt) with `pip install`.

Once that is complete, type `python3 RTB.py` and RTB will launch.

