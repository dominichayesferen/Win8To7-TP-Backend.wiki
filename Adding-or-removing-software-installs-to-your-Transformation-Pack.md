Adding and removing software installs to your Transformation Pack requires a few more steps. To start, go into `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases\Resources` in File Explorer.

<h1>Step 1 - add or remove your desired software's installer to the Resources folder</h1>

First of all, copy your desired software's setup executable into the `Resources` folder we just opened, and then rename it as closely as possible to what you'll name it in Resources later (so basically replace the `:` with a `_` in the file name).

If you're looking to remove software installs, delete the file, but continue with these steps.

<h1>Step 2 - add or remove it from the Resources</h1>

To begin, open up the SLN file in the `Win8to7 Setup Mode Phases` folder with Visual Basic/Studio, select `Win8To7 Setup Mode Phases` in the Solution Explorer, go into the `Project` menu and select `Win8To7 Setup Mode Phases Properties...`, and select the `Resources` tab in the project management area, then select `Images` in the top-left and choose `Files` in the resulting menu.

To remove an installer from your project, find it in the listed Resources, and select `Remove Resource`, followed by then confirming. You can optionally also expand `Resources` in the Solution Explorer and delete that installer from there too by selecting it and pressing DELETE on your keyboard, to clean Solution Explorer's listings up.

<h1>Step 3 - Name the resource</h1>

(skip to Step 4 if you're removing a software installation from your Transformation Pack)

Now you've added your software installation to your Resources, select it in your Resources and set its `Project File` value to match the format established on https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/How-files-in-the-Transformation-Pack-and-Setup-Mode-Phases-work for either `setupfile` if you want it to be used once to install a program and then be deleted after use, or `setuptool` if you want to reuse it later in the transformation process or use it during restoration or transformation backups removal.

<h1>Step 4 - Installing the program during transformation</h1>

For the next part, open `Form1.vb` with the Solution Explorer, and then press ENTER on your keyboard to enter code view. From here, you want to go to code denoted by the comment `First step: Run Installers`.

From here, if you added a program, copy one of the prior program installs, preferably matching the filetype of the setup executable you added, to the bottom of the set of installations (or inside `If forCustomise = False Then` if you don't want the program to be uninstalled during transformation pack updates) currently present, and adjust it to your newly added setup executable's needs.

Remember that the program must have a means of **silently installing** (and the code to launch the installer MUST turn silent mode on in it), unless you plan to figure out coding in installer automation yourself, as the user won't be able to interact with installers themselves during any of the transformation/updating/restoration/removal stages.

If you removed a program, find its code in this section of the code and delete it.

Afterwards, don't forget to change the `ChangeProgress` lines to have balanced progression between each installer again.

<h1>Step 5 - Uninstalling the program during restoration

tbd.