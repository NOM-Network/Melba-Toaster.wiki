Due to issues with Live2D plugin (memory leaks in the editor), it is recommended to use the exported version of this project for livestreams.

> If you want [songs](#song-support) to be in the live project, add them in `assets/songs` folder with proper before exporting.

1. Open the project in Godot

2. Navigate to `Project` -> `Export...` in the main menu

3. In the `Export` window, hit `Export All...`, then `Release`. Close the editor.

4. Navigate to `dist` folder

5. Copy-paste the `config` folder from the project root, change `prod.cfg` config accordingly

6. Launch `toaster.console.exe`