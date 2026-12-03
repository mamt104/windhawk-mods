# Windows 11 Taskbar Folders

Give the apps you use together one place on your Windows 11 taskbar. Open the folder and click a tile to launch its app. The folder can move between app buttons or stay beside Start with your other folders. The walkthrough follows a folder called **Windows tools** from its first right-click to its final position.

[Download Windhawk 2.0 beta](https://windhawk.net/beta) · [Download the 42-second walkthrough (MP4)](https://raw.githubusercontent.com/mamt104/windhawk-mods/taskbar-folders-xaml-preview/guides/taskbar-folders/walkthrough.mp4)

## Install on Windows 11 x64

1. Install Windhawk 2.0 beta or later. For beta 1, the Windows installer under **Assets** is named **windhawk_setup.exe**. [Official GitHub release](https://github.com/ramensoftware/windhawk/releases/tag/2.0.0-beta.1)
2. In Windhawk, open **Settings** and turn on **Show external mods (experimental)**.
3. Open **Explore**, search for **Windows 11 Taskbar Folders**, and open **Details** for the entry by **mamt104**.
4. Choose **Install**, read Windhawk’s external-mod notice, and select **Install at your own risk** to continue. Once the mod is enabled, go to the main taskbar.

On December 3, 2026, the external catalog offered **1.0**. Creating a folder and placing folders beside Start are available there. The walkthrough shows **1.0.14**, which adds direct dragging between app buttons. [Catalog listing](https://github.com/ramensoftware/windhawk-mods/pull/7969#issuecomment-7311791106) · [1.0.14 submission](https://github.com/ramensoftware/windhawk-mods/pull/7969)

<details>
<summary>Install the exact 1.0.14 build shown here</summary>

1. Download or copy the complete [1.0.14 source file](https://raw.githubusercontent.com/mamt104/windhawk-mods/f077859e91393c1f8b6ee9c4f5955b9de6878cb6/mods/taskbar-folders-xaml.wh.cpp).
2. If the catalog copy is enabled, disable it first so that only one copy handles the taskbar.
3. In Windhawk, open **Home → Create a new mod**. If the button is hidden, turn on **Developer mode** in **Settings**. Follow **Install development tools** or **Begin coding** if prompted.
4. Replace the editor template with the complete source. Select **Compile mod**, then make sure **Enable mod** is on. Continue with the right-click below.

</details>

## Create your first folder

Right-click **an empty part of the main taskbar**. Select **Create folder…**. In the **Create a taskbar folder** dialog, type **Windows tools** and click **Save**. The empty folder now has its own icon.

![A right-click on the empty taskbar opens the English menu. The pointer chooses Create folder…, enters Windows tools and clicks Save.](create-folder.gif)

## Put apps inside

- **Drag an app.** Drag a running app’s taskbar button over the folder. Pause to let the folder open, then release over the panel. You can also drop a shortcut from the desktop or File Explorer directly onto the folder icon.
- **Use a Jump List.** Right-click an app’s taskbar button and choose **Move to “Windows tools”**. The command includes the name you gave the folder.
- **Use the + button.** Open the folder and click **+**. In **Add to Windows tools**, search for an installed app and select the result. The folder opens again with its new tile.

Click a tile to launch its app. A running app keeps its own taskbar button, so you can still switch to its window directly.

![Notepad is dragged into the folder, Character Map is added through its English Jump List, and Task Manager is added from the + menu.](add-apps.gif)

## Choose where the folders live

Open **Home → Windows 11 Taskbar Folders → Details → Settings**. Under **Folder position on the taskbar**, choose a position and click **Save settings**.

| Position | What you can do |
| --- | --- |
| **Normal taskbar order** | In 1.0.14, drag the folder onto the left half of an app button to place it before that app, or the right half to place it after. Release when the row makes room. |
| **Immediately left of Start** | Keep the folders together immediately before Start. A divider marks the edge of the group. |
| **Immediately right of Start** | Keep the same group immediately after Start. Create a second folder with **Create folder…** and it joins the group. |

![A folder moves through the row in both directions. Saving the left and right settings moves Windows tools and Office together beside Start.](taskbar-position.gif)

The illustrated walkthrough uses the project’s panel and taskbar images, its folder-icon renderer, and the English commands from 1.0.14. Windows shows the menus in your configured display language. [Project images](https://github.com/mamt104/windhawk-mods/tree/94fc1a4a8a3459191976ffa62a93263b4537df9c) · [1.0.14 source](https://github.com/mamt104/windhawk-mods/blob/f077859e91393c1f8b6ee9c4f5955b9de6878cb6/mods/taskbar-folders-xaml.wh.cpp)
