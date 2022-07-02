Adding and removing file changes to your Transformation Pack is actually rather easy. To start, go into `Win8To7 Transformation Pack\Win8To7 Transformation Pack\Resources` in File Explorer or 7-Zip (you'll need to open one or more .7z files later in 7-Zip).

Before we begin, though, we need to decide something: Conditions for your file drops, if you're adding patches or file changes. You can remind yourself of what conditions are by visiting https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/How-files-in-the-Transformation-Pack-and-Setup-Mode-Phases-work, but the general status-quo here is that:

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