Win8To7 Getting Started is a replica of the Getting Started page from Microsoft Windows 7. In Transformation Pack Backend, it has different textures however to prevent any issues from assets use in that regard.

Depending on your transformation pack's target look and feel, you can either:

- Retexture Getting Started and compile it
- Give Getting Started a facelift of your choosing
- Remove Getting Started from your transformation pack entirely


<h1>Retexture Getting Started and compile it</h1>
As mentioned before, Getting Started looks like... this when you compile it from this source code:

![image](https://user-images.githubusercontent.com/11057934/175788057-164d8dd3-27e7-4b2d-9399-52a550d085f5.png)

However, if all you want to do is retexture it then you can simply close Visual Basic/Studio, and go into `Win8To7 Getting Started\Win8To7 Getting Started\Resources`, and from there replace all the images.

Once done, open up the Win8To7 Getting Started solution and build for the following build configurations:

- All CPUs
- 64-bit

The end-result can be found in `bin\Release`, and `bin\x64\Release` respectively.

Scroll down for where to place the resulting EXEs.

<h1>Give Getting Started a facelift of your choosing</h1>

Now, there may be a need to change Getting Started's design slightly, if not fully. Fortunately, with the power of Visual Basic/Studio's Form Designer, you can do just that.

For example, if you'd like to add Microsoft Windows Vista's Welcome Center header to it, you can do so. Literally anything is technically possible with this, so long as you know how to code in the added functionality to the Getting Started program.

Once done, open up the Win8To7 Getting Started solution and build for the following build configurations:

- All CPUs
- 64-bit

The end-result can be found in `bin\Release`, and `bin\x64\Release` respectively.

Scroll down for where to place the resulting EXEs.

<h1>Remove Getting Started from your transformation pack entirely</h1>

If you don't want your pack to have a Getting Started window, then you have two options:

1. Remove it entirely
2. Reduce the form to a hidden form that runs briefly to do the remaining user changes and then quits

Regardless of what you do, before doing this, go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources`, open `all_all_all_location.7z` in 7-Zip, and delete `ProgramData\Microsoft\Windows\Start Menu\Programs\Accessories\Welcome Center.lnk` from it.

<h2>Removing it entirely</h2>

Removing it entirely is as simple as deleting the `Win8To7 Getting Started` folder, and then going into the following files in `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources` in 7-Zip and deleting `Windows\System32\GettingStarted.exe`:

- `amd64_all_all_location.7z`
- `i386_all_all_location.7z`

Note that doing this will make you lose out on doing the following:

- Changes to `HKEY_CURRENT_USER\Software\Classes` (it's ill-advised to make these changes during Setup Mode Phases as it causes some, if not all, users (including newly created users) to be unable to make new Open With associations for some weird reason)
- Linking Sample folders to the user's Libraries-folders in Windows 8.1 and newer

<h2>Reducing the form to a hidden form that runs briefly to do the remaining user changes and then quits</h2>

Making the form a hidden form is a bit more complicated. First of all, you want to be in Form1 in the Designer, like so:

![image](https://user-images.githubusercontent.com/11057934/175789135-f4a162c7-82ea-4358-81e7-ce551e5d17cf.png)

From there, delete EVERYTHING in the form, until you're left with this empty window:

![image](https://user-images.githubusercontent.com/11057934/175789157-8e16c5b4-fdfe-4363-8dd2-c8889bf0caa1.png)

Once you've done that, go into the Form's Properties, and do the following:

1. Disable MaximiseBox and MinimiseBox
2. Disable ControlBox
3. Delete the MinimumSize
4. Set WindowState to Minimised
5. Set FormStyle to FixedSingle
6. Resize the form to the smallest possible size

If you've done all that, it should now look like this:

![image](https://user-images.githubusercontent.com/11057934/175789283-6875b1b9-b034-4505-8b19-96078263f013.png)

Now go to the Events (🌩) tab of Properties, and double-click Resize to create an event for it.

From there, write `Me.WindowState = FormWindowState.Minimized`, and save.

Now scroll up to the top and delete these Regions: "DWM stuff", "API reciever and functions", "Text for Getting Started pages", "Support for No DWM, and HC toolbar background", "Page changing", "Button double-click/actions", "Top right's button states and button press actions", and "All page buttons' states".

Then, scroll down to Form1_Load, and delete the If statement around `SetSystemVisualStyle(windir + "\resources\Themes\Aero\Aerolite.msstyles", "NormalColor", "NormalSize", 0)`, as well as this line itself.

Afterwards, scroll up to Form1_Load, and change the code of it from `RefreshDWM()` downwards to `End`, like so:

![image](https://user-images.githubusercontent.com/11057934/175789668-1d708a5d-314c-4a66-9eaa-210a62d32f68.png)

Finally, go into Solution Explorer and delete `DVDMakerGuide.vb` from the project.

Once you've done that, build for the following build configurations:

- All CPUs
- 64-bit

The end-result can be found in `bin\Release`, and `bin\x64\Release` respectively.

Scroll down for where to place the resulting EXEs.

<h1>Where to place the resulting EXEs</h1>

Assuming you haven't removed Getting Started from the Transformation Pack, you now have two compiled EXE files in `bin\Release` and `bin\x64\Release`.

Now you've got them, go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources` and open the following files in 7-Zip, moving the following files into them, overwriting existing GettingStarted.exe files:

- `bin\x64\Release\Win8To7 Getting Started.exe` into `amd64_all_all_location.7z`'s contained Windows\System32
- `bin\Release\Win8To7 Getting Started.exe` into `i386_all_all_location.7z`'s contained Windows\System32

Be sure to rename them to `GettingStarted.exe` first before adding the EXEs to the .7z files.