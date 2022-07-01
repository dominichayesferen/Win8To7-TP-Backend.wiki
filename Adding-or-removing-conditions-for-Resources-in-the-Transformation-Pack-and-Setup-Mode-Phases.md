Adding and removing conditions for Resources to be able to use in your Transformation Pack is relatively simple. 

NOTE: Some conditions present by default in Transformation Pack or Setup Mode Phases ARE NOT in the other of the two - this is because they aren't used in the respective part of the transformation pack, so there was no point bringing them over. We highly encourage you do the same with your added conditions to make maintaining code similarities between the two parts of your Transformation Pack that use this conditions system easier.

<h1>Adding or removing conditions in Setup Mode Phases</h1>

First, Setup Mode Phases, as this is the easier of the two to manage conditions in. To begin, open the Setup Mode Phases .sln file with Visual Studio/Basic. Once there, open `Functions.vb` in the Solution Explorer, and expand "Resource/File Extraction".

![image](https://user-images.githubusercontent.com/11057934/176956768-c515c343-e26d-4248-8466-fb0d6e65dace.png)

If you now see `ExtractEverything`, you're good to go. Our conditions management will only be in the expanses of that sub, for Setup Mode Phases.

<h2>Adding conditions</h2>

Adding a condition is easy. First, you want to decide what the condition's typing will be. By typing, I mean the categorising layed out earlier in the Wiki at https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/How-files-in-the-Transformation-Pack-and-Setup-Mode-Phases-work#how-the-file-names-work.

Generally, `ExtractEverything` goes from the order of top of code (first category of conditions) to bottom of code (drop type).

Anyway, with that said for Setup Mode Phases you'll want to clone the existing code for one of the other conditions, such as this:
```
If targetPath.StartsWith("DPRibbon_") And Not HKLMKey32.OpenSubKey("SOFTWARE\Win8To7").GetValue("Ribbon") = "win8" Then '  Skip DP Ribbon if not chosen
    Continue For
End If
```

...and change the StartsWith to be the ID you want your condition to have in Resources names, and GetValue("...") to be the way of checking the condition is satisfied (in our example it's something you choose in Transformation Pack, thus its value being set in the Registry is checked for).

<h2>Removing conditions</h2>

Removing conditions is really simple in Setup Mode Phases: You just find a condition you want to remove (or don't need to use in Setup Mode Phases), such as this example:
```
If targetPath.StartsWith("DPRibbon_") And Not HKLMKey32.OpenSubKey("SOFTWARE\Win8To7").GetValue("Ribbon") = "win8" Then '  Skip DP Ribbon if not chosen
    Continue For
End If
```

...and just delete those lines from the Sub. That's it, that undesired/unnecessary condition is now permanently gone from Setup Mode Phases, until you undo your changes.

wip