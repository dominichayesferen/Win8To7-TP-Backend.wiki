Setup Mode Phases is the main event of your Transformation Pack, in a sense. Its purpose is to be the actual installation process for the transformation pack, after the "Transformation Pack" portion sets everything up for the transformation process to begin, though it also handles all of these jobs:

- Transforming Windows, as mentioned prior
- Reverting Windows to its pre-transformation self
- Uninstallation
- In-place Updates

<h1>Transforming Windows</h1>

As mentioned prior, the first time you see Setup Mode Phases is when Windows is being transformed. Setup Mode Phases will temporarily take over your Windows installation by putting it into Setup Mode, so that minimal amounts of system files are in use to allow it to make changes to otherwise impossible to change system files, as well as making good use of the permissions it gains by doing so in order to prevent changing of file permissions in the process.

Throughout transformation, you'll see a screen like this one on the unmodified Transformation Pack Backend version of your transformation pack:

![image](https://user-images.githubusercontent.com/11057934/176962101-03d61f5c-0cfc-4b05-a559-e16a829b0b65.png)

However, you can retexture it using your own choice of assets, and can even completely redesign it if you would so wish to using the Form Designer in Visual Basic/Studio. This will be covered later in the Wiki, however.

<h1>Reverting Windows</h1>

Additionally, Setup Mode Phases takes care of if the user decides to revert Windows to how it was before they transformed it. Just like Transforming Windows, Setup Mode Phases re-enters Setup Mode to perform the restoration of files and settings, before uninstalling the transformation pack and any installed software added by it entirely.

Throughout restoration, you'll see a screen like this one on the unmodified Transformation Pack Backend version of your transformation pack:

![image](https://user-images.githubusercontent.com/11057934/176962903-68e20880-d321-4cc1-8d77-d1aace616a5b.png)

<h1>The uninstaller</h1>

Setup Mode Phases also encapsulates the uninstallation options window you see when accessing the uninstaller via Control Panel or Win8To7 Getting Started.

Without modifications, it looks like this in your transformation pack:

![image](https://user-images.githubusercontent.com/11057934/176963155-626aa694-ec66-4d4e-9c6d-0cefc60b913a.png)

While the unmodified Transformation Pack Backend is designed to have an uninstaller that looks consistent with the installer, you don't need to follow suit with your transformation pack - just note that it might look odd when jumping from the installer to the uninstaller by choosing an uninstall option in the installer, if they don't match. This, however, will be covered later in the Wiki.

<h1>Uninstalling the Transformation Pack</h1>

Not to be confused with reverting, Setup Mode Phases also handles the uninstallation process if the user ever chooses to uninstall your transformation pack.

Throughout uninstallation, you'll see a screen like this one on the unmodified Transformation Pack Backend version of your transformation pack:

![image](https://user-images.githubusercontent.com/11057934/176963689-617e4bf5-67f3-4ea7-9f34-6eec9976bef6.png)

<h1>Error Screen</h1>

In case of an exception or other failure occurring during transformation, uninstallation, or reverting of transformation, Setup Mode Phases also has an error screen to allow you helpful insight into what went wrong and an approximation of where it went wrong.

This, however, is only helpful if you make sure to add exception handling, for individual sections of code that could fail, that shows the Error Screen with a note indicating where in the code the issue happened in.

Without modifications, it looks something like this:

![image](https://user-images.githubusercontent.com/11057934/176964099-8f86ec15-5929-44b9-bf5b-150d3567c3e2.png)

The screen itself is simple - press ENTER to exit the process you were in the middle of doing and return to Windows to debug the issue.

<h1>In-place Updates</h1>

Finally, in-place updates are a special case. An in-place update is triggered by choosing "Configure or update transformation" in the installer (only available if the installer detects an existing installation of your transformation pack). They work by doing the following order of operations:

1. Reverting Windows and uninstalling most, but not all, programs (in the unmodified version's case all of the optional programs, and some of the non-optional programs) using the old install's Setup Mode Phases

2. Stage 2 from Transforming Windows, to install the new set of chosen programs to install, and clear backups of the old version of the transformation pack

3. Stage 4 from Transforming Windows, to patch system files again

**NOTE**: Reverting Windows in in-place updates does both Stage 3 and 4 of reverting, albeit with differences from the usual reverting process, and uses a clone of the Transforming Windows screen over the normal screen, thus if you want to redesign the transforming windows screen, make sure you do the same for the clone in `RestorationForm.vb` too
