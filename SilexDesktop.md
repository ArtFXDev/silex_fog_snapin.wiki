Silex Desktop is the desktop client for the pipeline.
With this software you can execute all actions of the ArtFX Pipeline on each dcc, like open scene, publish, conform etc.

## How to Deploy
```
📦silex-desktop
 ┣ 📜silex-desktop-Setup-1.0.10.exe // precompiled .exe for ArtFX
 ┗ 📜SilexDesktopDeploymentFog.png // screenshot of snapin
```

When the snapin is executed on a computer from ArtFX, an error will appear.
But don't worry this is a normal behaviour.

This error pop up because of fog execute snapin as system user, and this .exe is an electron app, and this electron app is installed under %appdata%/local but user system don't have %appdata%/local, but the install work for user "etudiant" because this is a custom build, to be installed as "etudiant".

This executable is only use to deploy for the first time the desktop, after the installation, Silex Desktop will check update periodically from her releases on Github repository and he will update automatically.



