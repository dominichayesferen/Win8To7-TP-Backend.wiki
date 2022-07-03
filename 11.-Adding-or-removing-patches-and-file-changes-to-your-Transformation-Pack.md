Adding and removing file changes to your Transformation Pack is actually rather easy. To start, go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources` in File Explorer or 7-Zip (you'll need to open one or more .7z files later in 7-Zip).

Before we begin, though, we need to decide something: Conditions for your file drops, if you're adding patches or file changes. You can remind yourself of what conditions are by visiting https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/5.-How-files-in-the-Transformation-Pack-and-Setup-Mode-Phases-work, but the general status-quo here is that:

- Your conditions are reflected in the .7z archive names too (to make them easier to identify outside Visual Basic/Studio since you can't rely on Resources names outside of them), in the same way as Resources names (though Resources names are taken into consideration unlike the .7z files' names during your transformation pack's transformation/removal/restoration execution)

- Your files don't get dropped if their .7z's conditions aren't satisfied

- Your files do get dropped if their .7z's conditions are satisfied

If you remember that, then you should be able to get the full use out of your .7z files. Anyway, before I explain how you add files to existing .7z files, let me quickly explain how to add more .7z files to use in conditions you might've added.

<h1>Adding more .7z files</h1>

Simply put, adding more .7z files is a relatively easy process:

1. Make the .7z file in the first place

2. Open up the SLN file in the `Win8to7 Transformation Pack` folder with Visual Basic/Studio

3. Select `Win8To7 Transformation Pack` in the Solution Explorer

4. Go into the `Project` menu and select `Win8To7 Transformation Pack Properties...`

5. Select the `Resources` tab in the project management area

6. Choose `Add Resource`'s dropdown button -> `Add Existing File...`

7. Change the file filter to be `All Files (*.*)` in the Open File dialog

8. Open your .7z file

9. Find your .7z file in the `Files` list of Resources

10. Make sure the name of the added resource is formatted properly as per the resource naming scheme

NOTE: Warnings may appear for some resources, due to the filename-incompatible resources names - you can safely ignore them.

<h1>Adding or removing file changes</h1>

Adding or removing file changes is easy - simply enter the `*_location.7z` that matches the condition set you want the added file drop to have (or the file drop you want to remove is in), and then go to where on the Windows Drive you'd like the file to drop to, and then:

- To add a file drop, drag the file you want to be dropped in that location into the 7-Zip window, and confirm adding the file
- To remove a file drop, select the file you want to remove, and press the DELETE key in the 7-Zip window to delete the file

**NOTE**: Some locations have specific names that get translated during files dropping - these folders are listed at the bottom of this page, though you can add your own auto-translated directories too if you add code to translate your new folders in `DoTheJob()` in `Form1.vb` of Transformation Pack.

<h1>Adding or removing file patches</h1>

Adding or removing file patches is the same - just follow the above section, but use a `*_res.7z` instead of a `*_location.7z` file, and add or remove .res files, instead of actual files.

Otherwise, they also follow the same folder name auto-translations as regular file changes do.

<h1>Auto-translating folder names</h1>

Finally, here are the currently supported folder names that, if named in the root of the .7z file, are automatically translated to different paths during dropping of files/patches:

- `STARTISBACK`: The Program Files folder for StartIsBack and StartIsBack+ (changes depending on architecture)

- `OPENSHELL`: The Program Files folder for Open-Shell

- `MEDIACENTER`: The folder Windows Media Center resides in (changes depending on how Windows Media Center was installed)

- `SIDEBAR`: The folder Windows Sidebar resides in

To add more, find the code denoted by the comment `Replace percentage paths with their actual paths`, and add your path-translating there.