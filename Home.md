<div align="center">

# Injecting guide
</div>

## Native protontricks
1. Install protontricks using commands like: ```sudo dnf install protontricks```
2. Download [this](https://github.com/adamhlt/DLL-Injector) injector.

3. **IMPORTANT!** Put both injector and cheat into tf2's prefix. Path:```/home/<your username>/.local/share/Steam/steamapps/compatdata/440/pfx/drive_c/```
<div align="center">
<img width="640" height="360" alt="1" src="https://github.com/user-attachments/assets/9ceafa64-dbb2-41d4-a42a-1258d96770a8" />
</div>
<div align="center">
Path is different because tf2 is installed on different drive
</div>

4. Launch TF2

5. Use command ```protontricks 440 winecmd``` or ```protontricks 440 wine cmd``` depending on what works for you
<div align="center">
<img width="640" height="360" alt="2" src="https://github.com/user-attachments/assets/1173b610-86ee-4288-b3a0-9961a9079394" />
</div>

6. Inject cheat with this command: ```<injector name> <cheat name> tf_win64.exe```
<div align="center">
<img width="640" height="360" alt="3" src="https://github.com/user-attachments/assets/c0d7b63d-39eb-4d2f-a8fc-4be92f15891e" />
</div>

7. Enable ```Insecure dialog bypass``` option
<div align="center">
<img width="640" height="320" alt="5" src="https://github.com/user-attachments/assets/6acfd94d-6c0a-498e-b6c2-1dd24942981e" />
</div>


## Flatpak protontricks (most steps are same)
1. Download [this](https://github.com/adamhlt/DLL-Injector) injector.

2. **IMPORTANT!** Put both injector and cheat into tf2's prefix. Path:```/home/<your username>/.local/share/Steam/steamapps/compatdata/440/pfx/drive_c/```
<div align="center">
<img width="640" height="360" alt="1" src="https://github.com/user-attachments/assets/9ceafa64-dbb2-41d4-a42a-1258d96770a8" />
</div>
<div align="center">
Path is different because tf2 is installed on different drive
</div>

3. Launch TF2

4. Install flatpak and set up flathub repo: ```sudo dnf install flathub``` and ```flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo```

5. Install protontricks using this command: ```flatpak install flathub com.github.Matoking.protontricks```

6. Open protontricks GUI using command (```flatpak run com.github.Matoking.protontricks```) or using a shortcut

7. Click on TF2 in the opened menu
<div align="center">
<img width="640" height="480" alt="1g" src="https://github.com/user-attachments/assets/b7fb088b-11ec-4e71-b55c-98d0da3df4b1" />
</div>

8. Click on ```Select the default wineprefix```

9. Click on ```Run wine cmd```, after winecmd opens, steps for injecting are same:

10. Inject cheat with this command: ```<injector name> <cheat name> tf_win64.exe```
<div align="center">
<img width="640" height="360" alt="3" src="https://github.com/user-attachments/assets/c0d7b63d-39eb-4d2f-a8fc-4be92f15891e" />
</div>

11. Enable ```Insecure dialog bypass``` option
<div align="center">
<img width="640" height="320" alt="5" src="https://github.com/user-attachments/assets/6acfd94d-6c0a-498e-b6c2-1dd24942981e" />
</div>


## If guide has a mistake or you have problems:
Read this guide again, or make an issue [here](https://github.com/linuxgamer/Amalgam-Linux/issues).
I know that images in guide are getting stretched and ugly...