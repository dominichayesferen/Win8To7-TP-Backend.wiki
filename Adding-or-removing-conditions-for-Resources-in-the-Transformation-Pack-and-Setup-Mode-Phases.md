Adding and removing conditions for Resources to be able to use in your Transformation Pack is relatively simple. 

**NOTE**: Some conditions present by default in Transformation Pack or Setup Mode Phases ARE NOT in the other of the two - this is because they aren't used in the respective part of the transformation pack, so there was no point bringing them over. We highly encourage you do the same with your added conditions to make maintaining code similarities between the two parts of your Transformation Pack that use this conditions system easier.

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

...and change the `StartsWith` to be the ID you want your condition to have in Resources names, and `GetValue("...")` to be the way of checking the condition is NOT satisfied (in our example it's something you choose in Transformation Pack, thus its value being set in the Registry is checked for not being the case, thus not satisfying the condition).

Remember that this code skips the resources that use this condition if the condition isn't satisfied (otherwise the resource is dropped if all conditions it has are satisfied).

<h2>Removing conditions</h2>

Removing conditions is really simple in Setup Mode Phases: You just find a condition you want to remove (or don't need to use in Setup Mode Phases), such as this example:
```
If targetPath.StartsWith("DPRibbon_") And Not HKLMKey32.OpenSubKey("SOFTWARE\Win8To7").GetValue("Ribbon") = "win8" Then '  Skip DP Ribbon if not chosen
    Continue For
End If
```

...and just delete those lines from the Sub. That's it, that undesired/unnecessary condition is now permanently gone from Setup Mode Phases, until you undo your changes.

<h1>Adding or removing conditions from Transformation Pack</h1>

Transformation Pack is a bit tougher, however, as it requires changes be made to two sections of code equally. Nonetheless, to begin open the Transformation Pack .sln file with Visual Studio/Basic. Once there, open `Form1.vb` in the Solution Explorer, enter code view by double-clicking the titlebar in the Form Designer, and expand "Transformation begins".

![image](https://user-images.githubusercontent.com/11057934/176958589-bb34f4f5-7044-488f-8589-57192cc976bf.png)

Now, to quickly explain where the two bits of code you need to both change, with the exact same changes as each other, are at:

<h2>First section of code to change</h2>

The first section of code is denoted by a comment saying `First run: `, as shown below:

![image](https://user-images.githubusercontent.com/11057934/176958764-07a100fb-06ec-45f8-ad51-54d680022b9a.png)

<h2>Second section of code to change</h2>

The second section of code is denoted by a comment saying `Second run: `, as shown below:

![image](https://user-images.githubusercontent.com/11057934/176958843-9c188c99-20d3-4316-a55a-d30f6c953e97.png)

<h2>Adding conditions</h2>

Adding a condition is easy. First, you want to decide what the condition's typing will be. By typing, I mean the categorising layed out earlier in the Wiki at https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/How-files-in-the-Transformation-Pack-and-Setup-Mode-Phases-work#how-the-file-names-work.

Generally, both sections of code you need to add this condition to go from the order of top of code (first category of conditions) to bottom of code (drop type).

Anyway, with that said for Transformation Pack you'll want to clone the existing code for one of the other conditions, such as this:
```
If targetPath.StartsWith("ReduceWinX_") And ReduceWinX.Checked = False Then 'Skip alt. Win+X if not chosen
    Continue For
End If
```

...and change the `StartsWith` to be the ID you want your condition to have in Resources names, and `.Checked` to be the way of checking the condition is NOT satisfied (in our example it's something you choose in Transformation Pack, thus the code checks if its checkbox is not checked, thus not satisfying the condition). Do that to both sections of code conditions are checked in, and you are golden.

Remember that this code skips the resources that use this condition if the condition isn't satisfied (otherwise the resource is dropped if all conditions it has are satisfied).

**NOTE**: If you're adding a condition you've also added to Setup Mode Phases, the IDs you gave your condition MUST both match (case sensitive) for the condition to work properly.

<h2>Removing conditions</h2>

Removing conditions is really simple in Transformation Pack too: You just find a condition you want to remove (or don't need to use in Setup Mode Phases), such as this example:
```
If targetPath.StartsWith("ReduceWinX_") And ReduceWinX.Checked = False Then 'Skip alt. Win+X if not chosen
    Continue For
End If
```

...and just delete those lines from both sections of the code conditions are checked in. Do that to both sections of code conditions are checked in, and that undesired/unnecessary condition is now permanently gone from Transformation Pack, until you undo your changes.