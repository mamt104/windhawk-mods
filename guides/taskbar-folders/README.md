# Taskbar Stacks – App Folders

![Office opens above the Windows taskbar and shows Word, Excel, photocraft and PowerPoint](media/office-opens.gif)

Click a folder on the main Windows 11 taskbar to see its apps. Click a tile to launch an app or switch to an open window, depending on your settings. [Install in Windhawk](#get-the-mod)

## Put the folder where you want it

![The Windhawk position menu and the taskbar preview changing together](media/placement-feedback.gif)

This example illustrates the three positions with icons from the project and the recording. To apply a position to your own taskbar, open the mod’s **Settings**, choose **Folder position on the taskbar** and select **Save settings**.

| Setting | What happens on the main taskbar |
| --- | --- |
| **Normal taskbar order** | Drag the folder onto the left half of an app button to place it before the app, or the right half to place it after. Release when the buttons make room. |
| **Immediately left of Start** | All your folders sit together immediately before Start. |
| **Immediately right of Start** | The same group sits immediately after Start. |

![Dragging Office along the taskbar in normal taskbar order](media/office-reorder.gif)

## Create a folder and add apps

1. Right-click **empty space on the main taskbar**. Select **Create folder…**. In **Create a taskbar folder**, enter a name such as **Office** and choose **Save**.

   ![Create folder… in the taskbar context menu](media/create-command.png)

   *The command added to the taskbar menu, reconstructed from the mod’s English menu entry.*

2. Open the folder and click **+**. Search for an installed app and select it. **Choose from file** also accepts one or more shortcuts or executables (`.lnk`, `.url`, `.appref-ms`, `.exe`).
3. To add an app already on the taskbar, right-click **that app’s button** and choose **Move to “Office”**. The command uses your own folder name. You can also drag a taskbar app over the folder, pause for the panel to open and drop it inside. Running apps keep their own taskbar buttons.

## Move shortcuts between the desktop and a folder

**From the desktop into a folder.** Drag a shortcut from the desktop or File Explorer onto the taskbar folder. You can release on its icon or pause for the panel to open and release inside. The desktop shortcut stays in place. The folder stores a copy of the shortcut.

**From a folder onto the desktop.** Open the folder and drag an app tile to an empty spot on the desktop. Release when **Place shortcut on desktop** appears. After Windows creates the shortcut, the tile leaves the folder. The app stays installed.

## Find the right command

![The English commands in the context menu of an empty taskbar folder](media/folder-context.png)

*Right-click menu for an empty folder, reconstructed from the mod’s English menu entries. When you add apps, their names appear below Open folder.*

| Where you click | What you can do |
| --- | --- |
| Right-click the folder’s taskbar icon | **Open folder**, launch a member by name, **Add apps…**, **Rename folder…** or **Delete folder…**. The XAML menu places members after the first five under **More apps**. |
| Open the folder and click **…** | **Add apps…**, **Rename folder…**, **Appearance**, **Create folder…**, **Delete folder…** or **Search this folder**. **Undo move** appears when the last change to the apps can be undone. |
| Right-click a tile inside the folder | **Remove from folder** removes that entry. Hold the first tile, then click others to select a group. Right-click a selected tile to remove the group, or drag the selection together. |

Drag tiles to reorder them. With the folder open, **Ctrl+F** searches inside it, **F2** renames it and **Ctrl+Z** undoes the last eligible change to its apps. With a tile focused, **Space** toggles its selection.

## Choose a design and click behavior

| Windhawk setting | Options |
| --- | --- |
| **Click on an already open app** | **Launch the app as usual** follows the shortcut. **Switch to its foremost window** looks for a matching open window when you click a tile or choose the app from the folder icon’s menu. If the matching windows are all minimized, it restores one. If it finds no match, it launches the app. |
| **Folder design** | **Windows**, **Prism**, **Nord**, **Mocha**, **Midnight OLED** or **Paper**. Change one folder under **… → Appearance**. **Use Windhawk setting** makes it follow the global choice again. |
| **Accent color** | Leave it blank for the Windows selection color and the design’s detail colors, or enter a color such as `#76B5F5` to override both. |

Menu names above are the mod’s English strings. The mod also provides Italian, Spanish, French and German labels.

Each Windows account has its own folders. Disabling the mod preserves their contents. When deleting a folder pinned by an older build or disabling the mod, it asks Explorer to unpin legacy icons. If one remains, right-click it and choose **Unpin from taskbar**.

## Get the mod

1. On Windows 11 x64, install Windhawk 2.0 beta or later. [Download Windhawk beta](https://windhawk.net/beta)
2. Open **Settings** in Windhawk and enable **Show external mods (experimental)**. Confirm the notice.
3. In **Explore**, search for **Taskbar Folders** or **Taskbar Stacks**. Open **Details** for the entry by **mamt104**. Choose **Install**, read the external-mod notice and confirm if you want to proceed.

The external catalog lists **Windows 11 Taskbar Folders 1.0** as of December 3, 2026. **Taskbar Stacks – App Folders 1.0.15** is the version submitted for review. The mod ID is `taskbar-folders-xaml`. The placement and click instructions below describe the submitted version. [Submission and review status](https://github.com/ramensoftware/windhawk-mods/pull/7969)

<details>
<summary>Try the submitted version in Windhawk</summary>

Download the complete source from the submission. If you already use a local copy, replace the source in **that copy’s editor** and compile it to keep its mod ID and folders. For a first local install, enable **Developer mode** under **Settings** if needed, select **Create a new mod**, replace the template with the downloaded source and select **Compile mod**. Follow the prompt to install the development tools if it appears. Enable only the copy you intend to use. [Download submitted source](https://raw.githubusercontent.com/mamt104/windhawk-mods/add-taskbar-folders-xaml-0.7.0/mods/taskbar-folders-xaml.wh.cpp)

</details>
