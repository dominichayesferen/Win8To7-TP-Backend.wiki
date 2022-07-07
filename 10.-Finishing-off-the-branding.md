Once you've made it this far in working on your transformation pack, now is a good time to work on the branding in your transformation pack.

Note that you'll need to already have:

- An ICO file for your Installer to use
- An ICO file for your Getting Started to use, assuming you're supplying Getting Started in your transformation pack
- An internal name to call your transformation pack in folders, Registry, and so on (e.g.: default is "Win8To7")
- A human-readable name to call your transformation pack in all the windows of it (e.g.: default is "Windows 8 to Windows 7 Transformation Pack Backend")

If you don't already have these finalised, now would be a good time to do so before you continue onward.

**NOTE**: When this page tells you to 'close all open tabs', DO SO as failure to do so can lead to the Replace runs breaking your whole project.

<h1>Getting Started</h1>

If you're using Getting Started in your pack, this is a good opportunity to change the icons it uses to fit in your transformation pack.

First, go into `Win8To7 Getting Started\Win8To7 Getting Started` and replace `Main.ico` with your icon.

Second, go up a directory, and open the `Win8To7 Getting Started` SLN file.

From here, close all open tabs, then open `Form1.vb` and `DVDMakerGuide.vb` with the Solution Explorer. Now go into the `Project` menu, and select `Win8To7 Getting Started properties...`

From here, ensure the icon for your program is set to the icon you selected.

![image](https://user-images.githubusercontent.com/11057934/177007324-8201ffa4-7824-47b0-b270-ddb15764b3ad.png)

While you're here, change `Assembly name` and `Root namespace` to what you want them to be called if you'd like.

Irregardless, then go into `Assembly Information`.

From here, change the fields to suit your branding, on the term that you make it distinctly identify itself as your Getting Started or Welcome Screen or whatever window for the Start Menu/Screen to identify it through. If you aren't using the Getting Started program as a visible part of your transformation pack, however, don't bother making it have distinct information.

![image](https://user-images.githubusercontent.com/11057934/177007546-ba32bcc2-cf3d-4cac-b021-ece537de829d.png)

Note that Assembly and File Versions are regarding the version of your transformation pack. If you want to pull in changes made to this repository over time, into your transformation pack, it's easier to just not change the versions currently set.

Once you've made these changes, press OK and then Save All. You can now close the `Win8To7 Getting Started` tab and switch to `Form1.vb [Design]`.

From there, click the window preview's titlebar once, then go into Properties and find a value called `Icon`. Once you've found it, change the value to your project's Main.ico file again.

Now go into `DVDMakerGuide.vb [Design]` and repeat the `Form1` steps.

Then, go into `Form1.vb [Design]` and double-click the titlebar to edit the code for `Form1.vb`, followed by pressing CTRL+H on your keyboard and replacing `Win8To7` with your internal transformation pack name, choosing to replace in the `Current Document`, and pressing `Replace All`.

Now, press CTRL+H on your keyboard and replace `Win8To7 Transformation Pack Backend` with your human-readable transformation pack name, choosing to replace in `All Open Documents`, and pressing `Replace All`.

Next, replace `Win8To7` with your internal transformation pack name, choosing to replace in `All Open Documents`, checking `Match Case`, and pressing `Replace All`.

Then, replace `win8to7` with your internal transformation pack name in lower-case, choosing to replace in `All Open Documents`, checking `Match Case`, and pressing `Replace All`.

Finally, save your changes and close Visual Basic/Studio, and then go into `Win8To7 Getting Started\Win8To7 Getting Started\Resources` and replace `gsicon.png` with a 16x16 PNG file conversion of `Main.ico` (you can use a program like RealWorld Icon Editor to convert your ICO file to the necessary PNG).

<h1>Registry Changes</h1>

First, go into `Win8To7 Registry Changes\Win8To7 Registry Changes` and replace `IconGroup1000.ico` with your icon.

Second, go up a directory, and open the `Win8To7 Registry Changes` SLN file.

From here, close all open tabs, then open `Module1.vb` with the Solution Explorer. Now go into the `Project` menu, and select `Win8To7 Registry Changes properties...`

From here, ensure the icon for your program is set to the icon you selected.

![image](https://user-images.githubusercontent.com/11057934/177008160-8eab2c1a-a928-4b13-87da-5943251a1f23.png)

While you're here, change `Assembly name` and `Root namespace` to what you want them to be called if you'd like.

Irregardless, then go into `Assembly Information`.

From here, change the fields to suit your branding, on the term that you make it distinctly identify itself as your Registry Changes to make it easy to identify the compiled executables from this when assembling your transformation pack later in the Wiki.

Note that Assembly and File Versions are regarding the version of your transformation pack. If you want to pull in changes made to this repository over time, into your transformation pack, it's easier to just not change the versions currently set.

Finally, save your changes and close Visual Basic/Studio.

**Note**: There's no need to edit the code, as the locations for Registry Backups, etc. are all determined by Setup Mode Phases, NOT Registry Changes. Speaking of...

<h1>Setup Mode Phases</h1>

Setup Mode Phases is where the icon changing part of this process gets most tedious (since there's so many windows to change the icons of). First, go into `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases` and replace `IconGroup1000.ico` with your icon.

Second, go up a directory, and open the `Win8To7 Setup Mode Phases` SLN file.

From here, close all open tabs, then open `Configs.vb`, `Credits.vb`, `ErrorScreen.vb`, `Form1.vb`, `Functions.vb`, `PrepForm.vb`, `RegistryTweaks.vb`, `RemovalBG.vb`, `RemovalForm.vb`, `RestorationForm.vb`, and `UninstallForm.vb` with the Solution Explorer. Now go into the `Project` menu, and select `Win8To7 Setup Mode Phases properties...`

From here, ensure the icon for your program is set to the icon you selected.

![image](https://user-images.githubusercontent.com/11057934/177008854-c02a99a5-b4a0-41ff-a9ed-030d8ce71b0e.png)

While you're here, change `Assembly name` and `Root namespace` to what you want them to be called if you'd like.

Irregardless, then go into `Assembly Information`.

From here, change the fields to suit your branding.

![image](https://user-images.githubusercontent.com/11057934/177008870-4cf28832-781a-43a0-81db-cf051f611b24.png)

Note that Assembly and File Versions are regarding the version of your transformation pack. If you want to pull in changes made to this repository over time, into your transformation pack, it's easier to just not change the versions currently set.

Once you've made these changes, press OK and then Save All. You can now close the `Win8To7 Setup Mode Phases` tab. From here on, go through each `... [Design]` tab, including the hidden ones, and do the following:

1. Click the window preview
2. Right-click
3. Select `Select ...Form` (according to the tab's name)
4. Go into Properties and find a value called `Icon`
5. Change that value to your project's `IconGroup1000.ico` file again
6. Change the `Text` value to use your human-readable name instead of the default human-readable name
7. Click the empty white space around the window preview, and press ENTER to enter code view
8. Close the `... [Design]` tab you were in

Do not close the non-Design tabs, though, as we need all of the tabs to be open for the next step.

Now, press CTRL+H on your keyboard and replace `Win8To7 Transformation Pack Backend` with your human-readable transformation pack name, choosing to replace in `All Open Documents`, and pressing `Replace All`.

Next, replace `Win8To7` with your internal transformation pack name, choosing to replace in `All Open Documents`, checking `Match Case`, and pressing `Replace All`.

Then, replace `win8to7` with your internal transformation pack name in lower-case, choosing to replace in `All Open Documents`, checking `Match Case`, and pressing `Replace All`.

Finally, save your changes and close Visual Basic/Studio.

<h1>Transformation Pack</h1>

Finally, Transformation Pack is left to change the branding for. First, go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack` and replace `IconGroup1000.ico` with your icon.

Second, go up a directory, and open the `Win8To7 Transformation Pack` SLN file.

From here, close all open tabs, then open `Credits.vb`, `Form1.vb`, and `PrepForm.vb` with the Solution Explorer. Now go into the `Project` menu, and select `Win8To7 Transformation Pack properties...`

From here, ensure the icon for your program is set to the icon you selected.

![image](https://user-images.githubusercontent.com/11057934/177008854-c02a99a5-b4a0-41ff-a9ed-030d8ce71b0e.png)

While you're here, change `Assembly name` and `Root namespace` to what you want them to be called if you'd like.

Irregardless, then go into `Assembly Information`.

From here, change the fields to suit your branding.

![image](https://user-images.githubusercontent.com/11057934/177008870-4cf28832-781a-43a0-81db-cf051f611b24.png)

Note that Assembly and File Versions are regarding the version of your transformation pack. If you want to pull in changes made to this repository over time, into your transformation pack, it's easier to just not change the versions currently set.

Once you've made these changes, press OK and then Save All. You can now close the `Win8To7 Transformation Pack` tab. From here on, go through each `... [Design]` tab, including the hidden ones, and do the following:

1. Click the window preview
2. Right-click
3. Select `Select ...Form` (according to the tab's name)
4. Go into Properties and find a value called `Icon`
5. Change that value to your project's `IconGroup1000.ico` file again
6. Change the `Text` value to use your human-readable name instead of the default human-readable name
7. Click the empty white space around the window preview, and press ENTER to enter code view
8. Close the `... [Design]` tab you were in

Do not close the non-Design tabs, though, as we need all of the tabs to be open for the next step.

Now, press CTRL+H on your keyboard and replace `Win8To7 Transformation Pack Backend` with your human-readable transformation pack name, choosing to replace in `All Open Documents`, and pressing `Replace All`.

Next, replace `Win8To7` with your internal transformation pack name, choosing to replace in `All Open Documents`, checking `Match Case`, and pressing `Replace All`.

Then, replace `win8to7` with your internal transformation pack name in lower-case, choosing to replace in `All Open Documents`, checking `Match Case`, and pressing `Replace All`.

<h2>Editing the credits</h2>

While you're here, you should also edit `Credits.vb` to your liking. I'd appreciate a link to this GitHub page to indicate it's powered by this Backend, but that's completely up to you to decide to do or not. Make sure to credit all the resources you've used in your transformation pack, including software and such, and be a good person and leave donation links for each piece of software if applicable.

**NOTE**: Due to your earlier changes, the mention of Backend that was in the credits might have changed to say your transformation pack's name due to your replacing of the prior string.

Once you're done editing `Credits.vb`, save all your changes, close both the `Credits.vb` and the `Credits.vb [Design]` tabs, and then go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack` in File Explorer, and copy all the files beginning in `Credits` to `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases`, replacing the existing files when prompted.

**TIP**: To add credits, copy existing credits and paste. Once pasted, they'll appear at the bottom - to move them, change their `Dock` value to `None`, drag them to where you want them to be using the top-left gripper/square, and then change their `Dock` value back to `Fill` (the big square in the middle of the dock options).

Finally, save your changes and close Visual Basic/Studio.