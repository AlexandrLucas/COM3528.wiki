> **Note:** *On the University Managed Desktops, you should follow these steps to launch VS Code every time you need to use it!*

#### Disclaimer:

Unfortunately, the way in which we need to launch Visual Studio Code in order for it to work properly with WSL-ROS is a bit convoluted. This seems to be something to do with the setup on the University Managed Desktops. Apologies that this isn't more straight forward, but as long as you follow the steps below at the start of each session, you *should* have no issues (hopefully!)

<a name="the_top" />

#### Procedure:

1. Launch VS Code from **the Windows Application Menu** by clicking the Windows Start Menu button ![](figures/gs/win_start_button.png), typing `"vscode"` (or just typing `"code"` works as well) and clicking on the application shortcut that should then appear in the list:

    <p align="center">
      <img src="figures/gs/win_menu_vscode.png" >
    </p>

1. You should have already [installed the Remote - WSL extension, as instructed on the Getting Started page](Getting-Started#vscode). If so, then a green icon should be visible in the bottom left-hand corner of the application window:

    <p align="center">
      <img width=600 src="figures/vscode/vscode_remotewsl_installed.png" >
    </p>

    Click this green icon and then click the `"New WSL Window using Distro..."` option in the menu that appears:

    <p align="center">
      <img width=600 src="figures/vscode/new_wsl_window.png" >
    </p>

1. Then, click on `"WSL-ROS"` to select it (it *should* be the only one in the list).

    <p align="center">
      <img width=600 src="figures/vscode/wsl_list.png" >
    </p>

1. A new VS Code instance should launch, and in this one you should see the green "Remote" icon in the bottom left-hand corner again, but this time the icon should also contain the text: `"WSL: WSL-ROS"`, indicating that the remote extension has been launched inside WSL-ROS:

    <p align="center">
      <img width=800 src="figures/vscode/new_vscode_window.png">
    </p>

1. Keep this new VS Code instance open, but close down the original one behind it.

1. Next, access the WSL-ROS filesystem by:
    1. Clicking the "Explorer" icon in the left-hand toolbar (or use the `Ctrl+Shift+E` keyboard shortcut),
    1. Clicking the blue `"Open Folder"` button,
    1. Clicking `"OK"` to select the default `/home/student/` filesystem location.

    <p align="center" >
      <img src="figures/vscode/wsl_filesystem_explorer.png" >
    </p>

1. Finally (we're nearly there, I promise!), you should be presented with a popup, asking if you trust the `/home/student [WSL: WSL-ROS]` folder. Tick the checkbox and click on the blue `"Yes, I trust the authors"` button:

    <p align="center">
      <img src="figures/gs/vscode_trust_dialog2.png">
    </p>

1. You can now navigate the WSL-ROS filesystem in the explorer window on the left-hand side of the VS Code screen. You'll need to use this to locate the packages and scripts that you create throughout this course!

    <p align="center">
      <img width=600 src="figures/vscode/wsl_filesystem.png" >
    </p>

1. It is important to make sure that the WSL - Remote extension is enabled inside the WSL-ROS environment, so ***make sure you can always see this icon in the bottom left-hand corner of your VS Code screen***:

<a name="remote_wsl_on" />

<p align="center">
  <img width=600 src="figures/vscode/vscode_remote_wsl_on.png" >
</p>

<p align="center"><strong><em>If you don't see this then <a href="#the_top">start again from the top</a>!</strong></em></p>
