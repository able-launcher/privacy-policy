# Frequently Asked Questions for Able Launcher

## Why no icon themes/packs, shadow/font/corner radius/padding setup, search in App Drawer, dragging actions everywhere?

I have used several launchers/user interfaces over the years and have formed strong opinions about a lot of these features:
- icons theming: I did have icon theming & shaping early on but removed it.  Seeing every app icon the same color, shape, style is something you enable, see what it looks like, and then turn back off.
- extra customizations: Omg.  A launcher that does this adds a choice for every single design decision and you end up overwhelmed with decisions.  If the launcher looks good out-of-the box, they end up feeling decisions you think you must make or feel like you missed an opportunity for something neat.
- search in App Drawer: Once you organize your apps into folders and tabs, your muscle memory takes over.  You know where you put things.  Typing to search each app on a device is the most non-practical interface design.  You forget what apps you have installed and it takes more clicks.
- dragging actions: While nice, it is more code and race conditions to troubleshoot (e.g. when long press, collapse window after pause, keep drag item visible, etc.)  Third party launchers built on Android's reference launcher get this because the reference launcher has it all worked out.  All of those launchers also have at least 5 times more lines of code.  I used to have more drag-to-resize & moving icons from the Drawer to the homescreen but you see the code and it's like "'long-press > add to home' or 'long-press, bring up a widget resizer' already worked just fine.  Why make it more complex?"

## How do I create folders in the app drawer?

1. Open the app drawer.
2. Tap the **Settings** (gear) icon in the top-right corner.
3. Select **Folders, Tabs & Hide Apps**.
4. On the **Folders** tab, tap **Add Folder** in the bottom-right corner.
5. Enter a folder name.
6. Select the apps to include, then tap **Done**.

## How do I add folders to the home screen?

> **Note:** A folder must be created in the app drawer before it can be added to the home screen.

1. Open the app drawer.
2. Long-press the folder.
3. Tap **Add to Home screen**.

## How do backups work?

Backups are saved locally to a selected folder via the device file manager.

**What is included:**
- **App drawer setup:** Folders, tabs, and hidden apps.
- **Dock configuration:** Saved dock slot layouts.
- **Preferences:** Dismissed onboarding tips and tutorial state.

> **Note:** Home screen layouts and widget placements are not backed up, as screen dimensions, grid availability, and widget configurations vary across devices.  Consequently, backkups of a home screen would not be as portable.  Additionally, backing up the App Drawer configuration is the bulk of setup.

### How to restore a backup

1. Open the app drawer.
2. Tap the **Settings** (gear) icon in the top-right corner.
3. Select **Backup & Restore**.
4. Tap **Restore Backup**.
5. Use the device file manager to locate and select the backup file.

> **Tip:** Create a backup once app drawer organization is complete to preserve an easy restore point.

## How do I switch back to a previous launcher or uninstall Able Launcher?

### Switch to another launcher

1. Open device **Settings**.
2. Go to **Apps** > **Default apps** > **Home app** (may appear as **Apps & notifications** on some devices).
3. Select the original launcher (e.g., Pixel Launcher, One UI Home) or another installed launcher.

> **Note:** Able Launcher does not alter, overwrite, or interfere with previous launcher home screens, icons, or widget layouts. Switching away leaves the Able Launcher configuration intact, allowing a return at any time without data loss.

### Uninstall Able Launcher

Android does not allow uninstalling the active default launcher. To uninstall:

1. Switch the default **Home app** to another launcher using the steps above.
2. Uninstall Able Launcher via **Settings** > **Apps** > **Able Launcher** or through the Google Play Store.
