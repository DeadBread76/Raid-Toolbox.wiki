### /!\ This guide is assuming you already installed [Python](https://github.com/DeadBread76/Raid-Toolbox/wiki/How-to-install-Python) and [pip](https://github.com/DeadBread76/Raid-Toolbox/wiki/How-to-install-pip)

**1.** Download RTB from [this page](https://github.com/DeadBread76/Raid-Toolbox)
You need to click on **Clone or download** then on **download ZIP**

![](https://i.imgur.com/GtZmpBr.png)
![](https://i.imgur.com/CM2OdoX.png)


**2.** unzip the file you just downloaded (if you don't know how to do that then you really are a lost cause)


**3.** Run main.py, it should handle the instalation of dependencies as well as stuff like FFmpeg

============================================================================================================
If there is a problem with the installation of the dependencies, use the following command in the RTB folder
```
pip install -r requirements.txt
```

For the record, the dependecies are:
* requests
* discord.py[voice]
* pynacl
* termcolor
* colorama
* youtube_dl
* pyperclip
* proxyscrape
* animation
* py-cpuinfo