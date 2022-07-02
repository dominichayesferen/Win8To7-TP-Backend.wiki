todo: Talk about icons, manifests, changing icons on every form, changing window titles on every form, and more.

Once you've made it this far in working on your transformation pack, now is a good time to work on the branding in your transformation pack.

Note that you'll need to already have:

- An ICO file for your Installer to use
- An ICO file for your Getting Started to use, assuming you're supplying Getting Started in your transformation pack
- An internal name to call your transformation pack in folders, Registry, and so on (e.g.: default is "Win8To7")
- A human-readable name to call your transformation pack in all the windows of it (e.g.: default is "Windows 8 to Windows 7 Transformation Pack Backend")

If you don't already have these finalised, now would be a good time to do so before you continue onward.

<h1>Getting Started</h1>

If you're using Getting Started in your pack, this is a good opportunity to change the icons it uses to fit in your transformation pack.

First, go into `Win8To7 Getting Started\Win8To7 Getting Started` and replace Main.ico with your icon.

Second, go up a directory, and open the `Win8To7 Getting Started` SLN file.

From here, open `Form1.vb` and `DVDMakerGuide.vb` with the Solution Explorer. Now go into the `Project` menu, and select `Win8To7 Getting Started properties...`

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

Finally, save your changes and close Visual Basic/Studio, and then go into `Win8To7 Getting Started\Win8To7 Getting Started\Resources` and replace `gsicon.png` with a 16x16 PNG file conversion of `Main.ico` (you can use a program like RealWorld Icon Editor to convert your ICO file to the necessary PNG).

<h1>Registry Changes</h1>
