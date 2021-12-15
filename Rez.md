Rez is used to composed virtual environment on the fly.

## Why Rez?
When you create new scene with SilexDesktop, rez is used to launch the right software in a virtual environment composed with the right context.
Rez is also used to switch to many environment : dev, beta, prod.
dev packages are store locally, beta and prod are store on the samba server (\\192.168.2.112)


You can find rez on github [here](https://github.com/nerdvegas/rez).

## Packages
Packages are store on a server : \\192.168.2.112\rez

![](https://github.com/ArtFXDev/silex_fog_snapin/blob/main/assets/rez/package_root.png)

For a performance issue, lib directory are copied locally when using ```rez-install-from-network``` snapin.

silex-rez are the root folder for all pipeline packages.

![](https://github.com/ArtFXDev/silex_fog_snapin/blob/main/assets/rez/silex_rez_package.png)

```
📦silex-rez packages
 ┣ 📂5rn  // 5rn packages projects, to require dependencies when needed
 ┃ ┣ 📂achromatic
 ┃ ┣ 📂fady
 ┃ ┣ 📂la_mouche
 ┃ ┣ 📂la_tielle_setoise
 ┃ ┣ 📂macula
 ┃ ┣ 📂my_dog_ate_the_moon
 ┃ ┣ 📂nelliebly
 ┃ ┣ 📂pek
 ┃ ┣ 📂quit_smoking
 ┃ ┣ 📂skyrace
 ┃ ┣ 📂supower
 ┃ ┣ 📂test_pipe
 ┃ ┣ 📂watchers
 ┃ ┣ 📂what_about_cooking
 ┃ ┗ 📜.rez
 ┣ 📂dcc  // dcc packages, for example, houdini install are the same on each computer
 ┃ ┣ 📂houdini
 ┃ ┣ 📂maya
 ┃ ┣ 📂nuke
 ┃ ┗ 📜.rez
 ┣ 📂silex  // pipepline packages
 ┃ ┣ 📂aiogazu
 ┃ ┣ 📂silex_client
 ┃ ┃ ┣ 📂beta.0.1.0
 ┃ ┃ ┗ 📂prod.0.1.0
 ┃ ┣ 📂silex_houdini
 ┃ ┃ ┣ 📂beta.0.1.0
 ┃ ┃ ┗ 📂prod.0.1.0
 ┃ ┣ 📂silex_maya
 ┃ ┃ ┣ 📂beta.0.1.0
 ┃ ┃ ┗ 📂prod.0.1.0
 ┃ ┣ 📂silex_nuke
 ┃ ┃ ┣ 📂beta.0.1.0
 ┃ ┃ ┗ 📂prod.0.1.0
 ┃ ┗ 📜.rez
 ┣ 📂softwares  // other software and render engine, to make variant per dccs
 ┃ ┣ 📂aces
 ┃ ┣ 📂arnold
 ┃ ┣ 📂python
 ┃ ┣ 📂tractor
 ┃ ┣ 📂vray
 ┃ ┗ 📜.rez
 ┗ 📜.rez  // .rez file is used with a custom rezconfig.py to go deeper on this packages directory tree.
```