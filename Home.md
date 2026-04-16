<div align="center">

# Injecting guide
</div>


## Using Protontricks
1. Install protontricks with your packet manager (apt, dnf, etc...)

2. Download [this](https://github.com/linuxgamer/DLL-Injector) injector. Use x64 (release) version.

3. **IMPORTANT!** Put both injector and cheat into tf2's prefix. Path:```/home/<your username>/.local/share/Steam/steamapps/compatdata/440/pfx/drive_c/```
<div align="center">
<img alt="1" src="https://github.com/user-attachments/assets/9ceafa64-dbb2-41d4-a42a-1258d96770a8" />
</div>
<div align="center">
_Path is different because tf2 is installed on different drive_
</div>

4. Create a .bat file in tf2's prefix with this inside:
```
@echo off
setlocal

:: config
set GAME_EXE=tf_win64.exe
set INJECTOR_PATH=<YOUR INJECTOR NAME>.exe
set DLL_PATH=<YOUR CHEAT NAME>.dll

:: inject DLL
"%INJECTOR_PATH%" "%DLL_PATH%" "%GAME_EXE%"
```
_Replace ```< YOUR XXX >``` with needed names, obviously. NOTE: injector, cheat, and the .bat file MUST be located in the same folder._

5. Launch TF2

6. ```cd``` into TF2's prefix.

7. Use command ```protontricks-launch --appid 440 <YOUR .BAT NAME>.bat``` to inject the cheat.


8. Enable ```Insecure dialog bypass``` option
<div align="center">
<img alt="5" src="https://github.com/user-attachments/assets/6acfd94d-6c0a-498e-b6c2-1dd24942981e" />
</div>

9. Automation: You can make a shell script that ```cd```'s into tf2 prefix and automatically lauches the .bat file, put it in ```~/.local/bin``` and even make a .desktop file for it!


### Flatpak protontricks: NOT RECOMMENDED due to weird flatpak packaging
1. Download [this](https://github.com/linuxgamer/DLL-Injector) injector. Use x64 (release) version.

2. **IMPORTANT!** Put both injector and cheat into tf2's prefix. Path:```/home/<your username>/.local/share/Steam/steamapps/compatdata/440/pfx/drive_c/```
<div align="center">
<img alt="1" src="https://github.com/user-attachments/assets/9ceafa64-dbb2-41d4-a42a-1258d96770a8" />
</div>
<div align="center">
_Path is different because tf2 is installed on different drive._
</div>

3. Install flatpak and set up flathub repo.

4. Install protontricks using this command: ```flatpak install flathub com.github.Matoking.protontricks```

5. Launch TF2

6. Open protontricks GUI using command (```flatpak run com.github.Matoking.protontricks```) or a shortcut

7. Click on TF2 in the opened menu
<div align="center">
<img alt="1g" src="https://github.com/user-attachments/assets/b7fb088b-11ec-4e71-b55c-98d0da3df4b1" />
</div>

8. Click on ```Select the default wineprefix```

9. Click on ```Run wine cmd```, after winecmd opens, inject cheat with this command: ```<injector name> <cheat name> tf_win64.exe:
<div align="center">
<img alt="3" src="https://github.com/user-attachments/assets/c0d7b63d-39eb-4d2f-a8fc-4be92f15891e" />
</div>

10. Enable ```Insecure dialog bypass``` option
<div align="center">
<img alt="5" src="https://github.com/user-attachments/assets/6acfd94d-6c0a-498e-b6c2-1dd24942981e" />
</div>


## Injecting on Windows
Linux fork runs on windows flawlessly! Any injector can be used, but [Xenos](https://github.com/DarthTon/Xenos) is the best one.


## Injecting on BSD
Because BSD doesnt have native protontricks and steam, using steam/tf2 in WINE is the only option. Steps would probably be like this:
1. Download [this](https://github.com/linuxgamer/DLL-Injector) injector and put it in ```drive_c``` folder in ```.wine```

2. Install steam using winetricks gui, then install tf2

3. Run tf2 and wine cmd (using winetricks)

4. Inject: ```<injector name> <cheat name> tf_win64.exe```

5. Enable ```Insecure dialog bypass``` option

I dont use BSD, so i could have made some mistakes in this part of guide.


# Known problems:
1. I wont give any support for FreeBSD injection: I never used it [#2](https://github.com/linuxgamer/Amalgam-Linux/issues/2)

2. Injection doesn't work on **gaming distos** (bazzite, cachyOS, etc...): Their optimisations break protontricks and i cant do anything about it, the only solution MAY be using [Prefixer](github.com/wojtmic/prefixer) but i didn test this. [#6](https://github.com/linuxgamer/Amalgam-Linux/issues/6)

3. Injection can break with flatpak protontricks: Try installing protontricks over pipx, flatpak version of it behaves weirdly [#6](https://github.com/linuxgamer/Amalgam-Linux/issues/6)

Also its a good idea to look at [all issues](https://github.com/linuxgamer/Amalgam-Linux/issues?q=is%3Aissue) if a rendom problem appears, maybe it was already resolved there.


## If guide has a mistake or you have problems:
Read this guide again, or make an issue [here](https://github.com/linuxgamer/Amalgam-Linux/issues).