Adding and removing software installs to your Transformation Pack requires a few more steps. To start, go into `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases\Resources` in File Explorer.

<h1>Step 1 - add or remove your desired software's installer to the Resources folder</h1>

First of all, copy your desired software's setup executable into the `Resources` folder we just opened, and then rename it as closely as possible to what you'll name it in Resources later (so basically replace the `:` with a `_` in the file name).

If you're looking to remove software installs, delete the file, but continue with these steps.

<h1>Step 2 - add or remove it from the Resources</h1>

To begin, open up the SLN file in the `Win8to7 Setup Mode Phases` folder with Visual Basic/Studio, select `Win8To7 Setup Mode Phases` in the Solution Explorer, go into the `Project` menu and select `Win8To7 Setup Mode Phases Properties...`, and select the `Resources` tab in the project management area, then select `Images` in the top-left and choose `Files` in the resulting menu.

To remove an installer from your project, find it in the listed Resources, and select `Remove Resource`, followed by then confirming. You can optionally also expand `Resources` in the Solution Explorer and delete that installer from there too by selecting it and pressing DELETE on your keyboard, to clean Solution Explorer's listings up.

<h1>Step 3 - Name the resource</h1>

(skip to Step 4 if you're removing a software installation from your Transformation Pack)

Now you've added your software installation to your Resources, select it in your Resources and set its `Project File` value to match the format established on https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/5.-How-files-in-the-Transformation-Pack-and-Setup-Mode-Phases-work for either `setupfile` if you want it to be used once to install a program and then be deleted after use, or `setuptool` if you want to reuse it later in the transformation process or use it during restoration or transformation backups removal.

<h1>Step 4 - Installing the program during transformation</h1>

For the next part, open `Form1.vb` with the Solution Explorer, and then press ENTER on your keyboard to enter code view. From here, you want to go to code denoted by the comment `First step: Run Installers`.

From here, if you added a program, copy one of the prior program installs, preferably matching the filetype of the setup executable you added, to the bottom of the set of installations (or inside `If forCustomise = False Then` if you don't want the program to be uninstalled during transformation pack updates) currently present, and adjust it to your newly added setup executable's needs.

Remember that the program must have a means of **silently installing** (and the code to launch the installer MUST turn silent mode on in it), unless you plan to figure out coding in installer automation yourself, as the user won't be able to interact with installers themselves during any of the transformation/updating/restoration/removal stages.

**NOTE**: Every program's Uninstall entry is given the `SystemComponent` setting to hide them from Programs and Features. To add your own value, first install the program, then find its ID via Registry Editor's Find function, by searching for its listing name in Programs and Features while in `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall`, `HKCU\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall`, `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`, or `HKLM\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall`, and then change the ID it sets `SystemComponent` for in your code to that ID you found via Registry Editor's Find.

If you removed a program, find its code in this section of the code and delete it.

Afterwards, don't forget to change the `ChangeProgress` lines to have balanced progression between each installer again.

<h1>Step 5 - Uninstalling the program during restoration</h1>

For this part, open `RestorationForm.vb` with the Solution Explorer, and then press ENTER on your keyboard to enter code view. From here, you want to go to code denoted by the comment `Uninstall programs that're installed`.

From here, if you added a program, copy one of the prior program uninstalls, preferably matching the filetype of the setup executable you added, to the bottom of the set of installations (or inside `If forCustomise = False Then` if you don't want the program to be uninstalled during transformation pack updates) currently present, and adjust it to your newly added setup executable's needs.

**NOTE**: Make sure to make the code delete the key you set to hide the program from Programs and Features before making it run the uninstaller.

If you removed a program, find its code in this section of the code and delete it.

<h1>Step 6 - Cleaning up the program's remaining contents after uninstallation by your transformation pack</h1>

For this part, open `RestorationForm.vb` with the Solution Explorer again, and go to the code denoted by the comment `DELETE FILES AND PROGRAM-LEFTOVERS`.

From here, add `programdirstodelete.Add(...)` lines respective to where your added installer installs to, to allow your transformation pack to clean up after the program's uninstaller.

If you removed a program, delete its directories from the directories to clean up there.

Finally, open `Form1.vb` with the Solution Explorer, and then press ENTER on your keyboard to enter code view. From here you want to go to the code denoted by the comment `DELETE FILES AND PROGRAM-LEFTOVERS FROM OLD TRANSFORMATION PACK VERSION`.

From here, add those same directories to the loop two lines below if you added `programdirstodelete.Add(...)` lines earlier, otherwise remove those same directories from the loop two lines below if you removed a program.