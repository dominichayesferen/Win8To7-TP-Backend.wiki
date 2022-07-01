<h1>Retexturing all the screens</h1>

If all you want to do is retexture Setup Mode Phases then you can simply close Visual Basic/Studio, and go into `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases\Resources`, and from there replace all the images with the images you would like to use.

Note that Back buttons are for the uninstall options window, progress spinner and branding are used for the Transforming Windows screen (and Customising Windows screen in `RestorationForm` respectively), and SetupBG is used throughout all of the screens and the uninstall options window.

<h1>Redesigning the Transforming Windows screen</h1>

To begin, open the Setup Mode Phases .sln file in Visual Basic/Studio, and then open `Form1.vb` via the Solution Explorer.

Before you redesign the Transforming Windows screen, you'll need to get the fake intro black screen thing out of the way. You can do this by clicking on it once, and then in Properties changing its Dock to None. Just remember to set it back to Fill once you're done redesigning this screen, though, to preserve the intro if desired.

Alternatively, if you don't want this screen to be like the login screen loading experience before Microsoft Windows 10 happened, you can delete `FakeIntro` entirely by clicking it once and pressing DEL or DELETE on your keyboard, followed by removing the pieces of code that reference it in `Form1_Load` in code view (or access them via the Error List).

![image](https://user-images.githubusercontent.com/11057934/176966333-72b3460d-68f0-4b5e-a3b7-2ae415be5600.png)
![image](https://user-images.githubusercontent.com/11057934/176966354-e2b7d0b1-95e0-41f3-a4fe-cca7778d8a5f.png)

With that done, you are now free to customise it to your heart's contempt. Just remember that there is also a High Contrast compatibility code-call to manage elements of it like the background of the screen and visibility of branding, all of which can be accessed in `Form1`'s code by expanding `HC compatibility` and then finding a Sub called `RefreshHC` in the expanded code.

![image](https://user-images.githubusercontent.com/11057934/176966634-3a762dbb-6f92-463b-b3cf-ea8e7cba5532.png)

<h1>Redesigning the uninstallation options screen</h1>

To begin, open `UninstallForm.vb` via the Solution Explorer.

Now you've opened `UninstallForm`, you are now free to customise it to your heart's contempt. Just remember that there is also a High Contrast compatibility code-call to manage elements of it like the background of the screen and visibility of branding, all of which can be accessed in `UninstallForm`'s code by expanding `HC compatibility` and then finding a Sub called `RefreshHC` in the expanded code.

Additionally, be aware that there are other pages in this form, being accessible by bringing the following items to the front via selecting them in the Properties dropdown, right-clicking their white corner-square (or gripper if they have one), and selecting `Bring To Front`:

- Uninstall Options: `Page1`

- Confirm Uninstallation?: `PageConfirmRemove`

- Confirm Revert?: `PageConfirmRestore`

- Processing task: `PageTransform`

Once done, make sure to bring `BackArea` to the front, too, to restore the back button. 

<h1>Redesigning the restoration screen</h1>

Redesigning the restoration screen is the exact same process as restoring the Transforming Windows screen, only this time with `RestorationForm.vb` instead of `Form1.vb`.

However, if you're adventurous enough, you can bring over the percentage from 'Customising Windows' mode to use in both modes of restoration, so long as you know what you are doing in order to accomplish that.

<h1>Redesigning the uninstallation screen</h1>

Finally, redesigning the uninstallation screen is also the exact same process as restoring the Transforming Windows screen, only this time with `RemovalForm.vb` instead of `Form1.vb`, however you should also be aware of the other part of this screen, the background, which can be accessed and redesigned to your liking via `RemovalBG.vb`, or alternatively removed altogether if you want to make the window in this screen full-screen.

Just note that on the unmodified Transformation Pack Backend version of your transformation pack the `RemovalForm` window uses the Windows Classic theme instead, thanks to `SetThemeAppProperties(0)`. 