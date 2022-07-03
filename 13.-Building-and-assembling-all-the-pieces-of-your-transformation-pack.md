<h1>Prerequisites</h1>

So you're finally ready to begin testing your transformation pack. Now all that is left is to prepare to Build all the parts of your transformation pack. But, before you can do that, you need to make some preparations first.

To prepare Visual Studio/Basic for this, you need to change a few settings.

<h2>Step 1 - enable Expert Settings</h2>

First, you'll need to enable Expert Settings. To do so, go into `Tools` -> `Settings` and select `Expert Settings`. Visual Studio/Basic will briefly refresh, but afterwards you should now have a separated `Build` menu.

![image](https://user-images.githubusercontent.com/11057934/177055156-376b7d66-fd37-4105-b464-75e4e8a6a834.png)

<h2>Step 2 - enable Advanced Build Configurations</h2>

Finally, you'll need to enable Advanced Build Configurations. To do so, go into 'Tools' and select `Options...`. You'll see an options window, from here go into `Projects and Solutions` -> `General`, and tick `Show advanced build configurations` and then press `OK`.

![image](https://user-images.githubusercontent.com/11057934/177055230-68d1fb34-369c-42a8-833b-69571e2c29dc.png)

If you now see `Configuration Manager...` as an option in `Build`, you are good to go, as we'll need to use it for some of these steps.

<h1>Building Getting Started</h1>

If you deleted Getting Started entirely from your transformation pack, skip this step. However, if you use Getting Started in any form in your transformation pack, do not skip this step.

To begin, open the Getting Started .sln file in Visual Basic/Studio. From here, select `Win8To7 Getting Started` in the Solution Explorer.

Now, follow these steps in order:

![image](https://user-images.githubusercontent.com/11057934/177055427-363c81d6-7114-4660-83db-8d4947364ce9.png)

1. Go into `Build` and select `Configuration Manager...`, and set the `Active solution platform` to `x64` (if set to it already, go to step 2)

2. Hit `Close`

3. Go into `Build` and select `Build Win8To7 Getting Started`, ensuring it ends up saying `Build succeeded` in the bottom-left corner of Visual Studio/Basic before continuing

4. Go into `Build` and select `Configuration Manager...`, and set the `Active solution platform` to `x86`

5. Hit `Close`

6. Go into `Build` and select `Build Win8To7 Getting Started`, ensuring it ends up saying `Build succeeded` in the bottom-left corner of Visual Studio/Basic before continuing

7. Close Visual Basic/Studio

<h1>Building Registry Changes</h1>

To begin, open the Registry Changes .sln file in Visual Basic/Studio. From here, select `Win8To7 Registry Changes` in the Solution Explorer.

Now, follow these steps in order:

![image](https://user-images.githubusercontent.com/11057934/177055883-bbb009b3-44f7-4723-80d4-fc14ae1af35f.png)

1. Go into `Build` and select `Configuration Manager...`, and set the `Active solution platform` to `x64` (if set to it already, go to step 2)

2. Hit `Close`

3. Go into `Build` and select `Build Win8To7 Registry Changes`, ensuring it ends up saying `Build succeeded` in the bottom-left corner of Visual Studio/Basic before continuing

4. Go into `Build` and select `Configuration Manager...`, and set the `Active solution platform` to `x86`

5. Hit `Close`

6. Go into `Build` and select `Build Win8To7 Registry Changes`, ensuring it ends up saying `Build succeeded` in the bottom-left corner of Visual Studio/Basic before continuing

7. Close Visual Basic/Studio

<h1>Preparing Setup Mode Phases for Building</h1>

Before you can compile Setup Mode Phases, you need to add the built Registry Changes executables to its Resources folder. To do this:

1. Go to `Win8To7 Registry Changes\Win8To7 Registry Changes\bin\x64\Release` in File Explorer
2. Rename the non-vshost executable file, with your chosen icon on it, to `amd64_all_all_setuptool_regchange.exe` (the `.exe` at the end of the file name needs to be there so that, with file-types visible, it ends with `.exe.exe`)
3. Move the newly renamed executable file to `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases\Resources`, overwriting the old file when prompted
4. Go to `Win8To7 Registry Changes\Win8To7 Registry Changes\bin\Release` in File Explorer
5. Rename the non-vshost executable file, with your chosen icon on it, to `i386_all_all_setuptool_regchange.exe` (the `.exe` at the end of the file name needs to be there so that, with file-types visible, it ends with `.exe.exe`)
6. Move the newly renamed executable file to `Win8To7 Setup Mode Phases\Win8To7 Setup Mode Phases\Resources`, overwriting the old file when prompted

Additionally, this is the final chance for you to replace the remaining supplementary executable files, explained in https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/2.-What-are-the-Supplementary-Executables%3F, with the installers for those programs, or programs themselves in the case of `setuptool` executables. **If you do not replace them, your transformation pack will fail transformation.**

**NOTE**: Windows's icon cache might show non-supplementary-executable executables with the supplementary executable icon - as long as their `Properties` -> `Details` indicate their product isn't `Supplementary Setup File Executable` or similar, they are no longer Supplementary Executables.

<h1>Building Setup Mode Phases</h1>

**NOTE**: From here on out, you do not need to use `Configuration Manager...` anymore, as the rest of these executables are built for x86 only.

To begin, open the Setup Mode Phases .sln file in Visual Basic/Studio. From here, select `Win8To7 Setup Mode Phases` in the Solution Explorer.

Now go into `Build` and select `Build Win8To7 Setup Mode Phases`, ensuring it ends up saying `Build succeeded` in the bottom-left corner of Visual Studio/Basic before closing Visual Studio/Basic.

<h1>Preparing Transformation Pack for Building</h1>

You're nearly done. Before you can compile Transformation Pack, you need to add the built Setup Mode Phases executable to its Resources folder. To do this:

1. Go to `Win8To7 Transformation Pack\Win8To7 Transformation Pack\bin\Release` in File Explorer

2. Rename the non-vshost executable file, with your chosen icon on it, to `all_all_all_setuptool_setup.exe` (the `.exe` at the end of the file name needs to be there so that, with file-types visible, it ends with `.exe.exe`)

3. Move the newly renamed executable file to `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources`, overwriting the old file when prompted

(if you've completely removed Getting Started from your Transformation Pack, skip to the next section)

4. Go to `Win8To7 Getting Started\Win8To7 Getting Started\bin\x64\Release` in File Explorer
5. Rename the non-vshost executable file, with your chosen icon on it, to `GettingStarted`
6. In a new File Explorer window, go to `Win8To7 Getting Started\Win8To7 Getting Started\bin\Release` in File Explorer
7. Rename the non-vshost executable file, with your chosen icon on it, to `GettingStarted`
8. Go to `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources\amd64_all_all_location.7z` in 7-Zip
9. From there, go to `Windows\System32` inside the 7z file
10. Drag `GettingStarted` from your `Win8To7 Getting Started\Win8To7 Getting Started\bin\x64\Release` File Explorer window into 7-Zip, and confirm adding the file to your archive in 7-Zip
11. Leave `amd64_all_all_location.7z` in 7-Zip, and then enter `i386_all_all_location.7z` in 7-Zip
12. From there, go to `Windows\System32` inside the 7z file
13. Drag `GettingStarted` from your `Win8To7 Getting Started\Win8To7 Getting Started\bin\Release` File Explorer window into 7-Zip, and confirm adding the file to your archive in 7-Zip

<h1>Building your Transformation Pack</h1>

To begin, open the Transformation Pack .sln file in Visual Basic/Studio. From here, select `Win8To7 Transformation Pack` in the Solution Explorer.

Now go into `Build` and select `Build Win8To7 Transformation Pack`, ensuring it ends up saying `Build succeeded` in the bottom-left corner of Visual Studio/Basic before closing Visual Studio/Basic.

After that, proceed to the final page of this Wiki for testing tips and instructions.