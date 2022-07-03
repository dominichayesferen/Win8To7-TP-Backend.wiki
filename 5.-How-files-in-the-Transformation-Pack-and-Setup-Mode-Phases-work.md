Since you'll need to be familiar with these files when editing your Transformation Pack, this part of the Wiki explains how the files in the transformation pack work.

You've probably seen a file like this when looking in the Resources of Transformation Pack and Setup Mode Phases respectively:

`all_9200_all_setupfile:Glass8.exe`

In this case, it is the Glass8 installer for 8.0, configured to drop on all architectures, if Windows 8.0 is in use, no matter the configurations set during transformation, and is destined to be dropped into `%WINDIR%\Win8To7\SetupFiles`.

These are resources with specific file name structures, which are explained below, of which are only ever used when determining whether and where to extract the resources to.

<h1>How the file names work</h1>

The filenames are specially crafted in the transformation pack to have conditions between them, so that only the appropriate files for your transformation configuration are ever dropped.

In order of left to right, and split with _s, these are what each part represents:

<h2>Architecture</h2>

* int: Internal resource - ignored irregardless as it's not meant for dropping but rather only meant for usage inside the application

* all: Dropped on all architectures

* amd64: Dropped only on 64-Bit installations

* i386: Dropped only on 32-Bit installations

<h2>Build</h2>

* all: Dropped on both Windows 8.0 and 8.1 (in this Backend's code, it is determined by Windows NT Kernel Versions instead - 6.2 vs 6.3 respectively)

* 9200: Dropped only on Windows 8.0, aka 6.2

* 9600: Dropped only on Windows 8.1, aka 6.3

<h2>Setting</h2>

This one is the most complex of all the options, as it dictates the file being dropped only if a certain setting is turned on. Thus, to make it more organised, this is split, below, into each setting:

* all: Dropped no matter what settings are chosen

<h3>Branding</h3>

* Branding7Pro: Dropped if "Windows 7 Professional" branding is selected

* Branding7Home: Dropped if "Windows 7 Home Premium" branding is selected

* Branding7Ult: Dropped if "Windows 7 Ultimate" branding is selected

* Branding7Enterprise: Dropped if "Windows 7 Enterprise" branding is selected

* Branding7Starter: Dropped if "Windows 7 Starter" branding is selected

* Branding8Pro: Dropped if "Windows 8 Professional" branding is selected

* Branding8Home: Dropped if "Windows 8 Home" branding is selected

* Branding8Enterprise: Dropped if "Windows 8 Enterprise" branding is selected

* Branding8Starter: Dropped if "Windows 8 Starter" branding is selected

<h3>Ribbon type</h3>

* DPRibbon: Dropped if Windows 8 DP/ConP Ribbon is selected

* 7Ribbon: Dropped if Windows 7 Ribbon is selected

<h3>Start Menu program</h3>

* SMEx7ForWin8: Dropped if Ex7ForW8 is selected

* SMStartIsBack: Dropped if StartIsBack is selected

* SMOpenShell: Dropped if OpenShell is selected

<h3>Theme variant</h3>

* ShinelessTheme: Dropped if Shineless Theme is selected

* ShineTheme: Dropped if Shiny Theme is selected

<h3>File modifications</h3>

* AllowShell32: Dropped if "Use Windows 7 File Copying dialog" is selected

* AllowUserCPL: Dropped if "Use Windows 7 User Accounts" is selected

<h3>Optional software</h3>

* AllowUXThemePatcher: Dropped if UXThemePatcher is selected for installation

* Allow7Games: Dropped if Windows 7 Games is selected for installation

* Allow7Gadgets: Dropped if Windows 7 Gadgets is selected for installation

* AllowMediaCenter: Dropped if Windows Media Center is selected for installation

* Allow7TaskManager: Dropped if Windows 7 Task Manager is selected for installation

<h3>Change Win+X layout</h3>

* ReduceWinX: Dropped if "Change Win+X layout to Windows 7 layout" is selected

* NotReduceWinX: Dropped if that isn't selected

<h3>SKU differences</h3>

* Starter: Dropped if Windows 8.x Starter is transformed

* NotStarter: Dropped if any SKU of Windows 8.x but Starter is transformed

* NotPro: Dropped if any SKU of Windows 8.x but Professional is transformed

<h2>Drop type</h2>

Finally, the drop type. This CANNOT be 'all', and can be the following values:

* setupfile: Dropped to %WINDIR%\Win8To7\SetupFiles

* setuptool: Dropped to %WINDIR%\Win8To7\SetupTools

* res: (.7z only) Extracted to %WINDIR%\Win8To7\ResChanges

* location: (.7z only) Extracted to %WINDIR%\Win8To7\FileReplacements

* userlocation: (.7z only) Extracted to %WINDIR%\Win8To7\UserFileReplacements

* setupone: Dropped to %WINDIR%\System32\OldNewExplorer

<h2>Target path/name</h2>

In the case of setupfile, setuptool, and setupone, there is a final bit after a `:` - this is the file name the file will be dropped as having name-wise, filetype included. Note that in File Explorer, this will take the form of a `_` instead - this is just due to file path limitations - inside Visual Basic/Studio it bares the proper `:` instead.

<h2>Adding more</h2>

You can add or remove your own conditions to your transformation pack, and in the case of targeting other Windows versions you will NEED TO do so. You can find out how to in the next page of the Wiki.

Please also note that some of these are omitted from Setup Mode Phases (e.g.: branding), as they are not used in Setup Mode Phases. You can safely omit any of them you add to Setup Mode Phases, in that same way, if you don't use them outside of Transformation Pack.