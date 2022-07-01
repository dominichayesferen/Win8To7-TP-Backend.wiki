Adding and removing conditions for Resources to be able to use in your Transformation Pack is relatively simple. 

NOTE: Some conditions present by default in Transformation Pack or Setup Mode Phases ARE NOT in the other of the two - this is because they aren't used in the respective part of the transformation pack, so there was no point bringing them over. We highly encourage you do the same with your added conditions to make maintaining code similarities between the two parts of your Transformation Pack that use this conditions system easier.

<h1>Adding or removing conditions in Setup Mode Phases</h1>

First, Setup Mode Phases, as this is the easier of the two to manage conditions in. To begin, open the Setup Mode Phases .sln file with Visual Studio/Basic. Once there, open `Functions.vb` in the Solution Explorer, and expand "Resource/File Extraction".

![image](https://user-images.githubusercontent.com/11057934/176956768-c515c343-e26d-4248-8466-fb0d6e65dace.png)

If you now see `ExtractEverything`, you're good to go. Our conditions management will only be in the expanses of that sub, for Setup Mode Phases.

wip