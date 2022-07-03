Designing the Transformation Pack is a very similar process to designing the Uninstallation Options window from https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/Designing-Setup-Mode-Phases-screens#redesigning-the-uninstallation-options-screen. To begin, open the Transformation Pack .sln file in Visual Basic/Studio, and then open `Form1.vb` via the Solution Explorer.

Now you've opened `Form1`, you are now free to customise it to your heart's contempt. Just remember that there is also a High Contrast compatibility code-call to manage elements of it like the background of the screen and visibility of branding, all of which can be accessed in `Form1`'s code by expanding `HC compatibility` and then finding a Sub called `RefreshHC` in the expanded code.

Additionally, be aware that there are other pages in this form, being accessible by bringing the following items to the front via selecting them in the Properties dropdown, right-clicking their white corner-square (or gripper if they have one), and selecting `Bring To Front`:

* Page 1 (only in pre-transformation): `Page1`

* Options Page (only in post-transformation): `PageOptions`

* Page 2 - Terms and Conditions: `Page2`

* Page 3 - Branding and Ribbon: `Page3`

* Page 4 - Start Menu: `Page4`

* Page 5 - Glass and Window Colours: `Page5`

* Confirmation (and extra options) Page: `PageConfirm`

* Preparing Transformation: `PageTransform`

Once done, make sure to bring `BackArea` to the front, too, to restore the back button.


<h1>Redesigning the loading/Splash Screen</h1>

Furthermore, there is also a Splash Screen shown while your Transformation Pack is loading - to customise it, open `PrepForm.vb` via the Solution Explorer, and then customise it to your heart's contempt as well.

<h1>Editing the credits</h1>

While you're here, you should also edit `Credits.vb` to your liking. I'd appreciate a link to this GitHub page to indicate it's powered by this Backend, but that's completely up to you to decide to do or not. Make sure to credit all the resources you've used in your transformation pack, including software and such, and be a good person and leave donation links for each piece of software if applicable.

Once you're done editing `Credits.vb`, save all your changes, close both the `Credits.vb` and the `Credits.vb [Design]` tabs, and then go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack` in File Explorer, and copy all the files beginning in `Credits` to `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases`, replacing the existing files when prompted.

<h1>Editing the Terms and Conditions</h1>

Finally, you should also edit the Terms and Conditions in `Form1.vb` so that they are fully applicable to your project and the software you provide in your Transformation Pack. Just maybe add a line still about the Win8To7 Transformation Backend Project, like Windows 8 to Windows 7 Transformation Pack did in their Terms and Conditions.