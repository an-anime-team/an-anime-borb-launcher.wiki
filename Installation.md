**For Steam deck users: Refer to the <a href="#-any-distribution-flatpak">Flatpak</a> section**.
## <img src="https://www.flatpak.org/favicon.ico" width="23"/> Any distribution (Flatpak)
First you will have to open up a terminal and add the Flathub repository.
```
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```
The next step would be to add the launcher repository as well. Note: If you want to apply these changes just for your current user, add the `--user` flag.
```
flatpak remote-add --if-not-exists launcher.moe https://gol.launcher.moe/gol.launcher.moe.flatpakrepo
```
Lastly, you can install the launcher by running the following:
```
flatpak install launcher.moe moe.launcher.an-anime-borb-launcher
```

Flatpak has additional configuration options <a href="https://github.com/an-anime-team/an-anime-game-launcher/wiki/Additional-configuration">which you can view here</a>