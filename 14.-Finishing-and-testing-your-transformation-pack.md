Just like that, you've now built your transformation pack. Congrats, although this is the first build and is likely to face bugs, especially if you've added functionality to this transformation pack or whatever.

Anyway, you'll find your Transformation Pack in `Win8To7 Transformation Pack\Win8To7 Transformation Pack\bin\Release`.

Before you upload it to the wild somewhere, it'd be for the best to test your transformation pack. You can do this by running the non-vshost executable file in the aforementioned folder. However, here are some tips for testing your code:

<h1>Testing tips</h1>

<h2>Test in at least one foreign language Windows install</h2>

The first important thing to test is a Windows install installed via an ISO that installs Windows in a non-native language, such as a Japanese ISO to test as someone who speaks English. While you shouldn't expect everything to change as intended (e.g.: Branding), if it makes it from start to finish without failing in transformation, restoration, backups removal, and in-place updates, you're good to go in this front.

<h2>Test with a user who has spaces in their C:\Users folder, and one who doesn't</h2>

The next important thing to test is with both no-spaces home folders being present and home folders with spaces being present. It's best to test these on their own, and not both at once, before testing both at once, in case of any failures only triggered by one of the two scenarios. This makes sure your code doesn't trip up when paths with spaces are present.

<h2>Test with the latest Windows Updates</h2>

Another important thing to test is with a fully updated copy of your targeted Windows version. It should be self-explanatory, but if it doesn't work with the latest Windows Updates you need to go back to the drawing board and figure out what went wrong.

<h2>Test with all targeted architectures of Windows</h2>

For example, if you're targeting 64-bit and 32-bit, test your transformation pack on both 64-bit and 32-bit.

<h2>Test with all targeted SKUs of Windows</h2>

For example, if you're targeting the Starter SKU, alongside all other SKUs of your target Windows version, make sure you run the transformation pack on Starter, and then also test it on every other SKU you intend your transformation pack to run on, just to be safe. 

<h2>Test with new users</h2>

Before transforming, make a new user and log into, and then out of, them. After transforming, make another new user and log into them, to check that their default configurations are working properly, and log into your prior newly created user too to check their configurations are working properly too.

<h2>Test ALL the operations</h2>

Finally, make sure to test each possible operation:

- Transformation
- Reverting
- Removing backups and uninstalling
- Transformation after Reverting
- Updating the currently installed transformation (by running it again)

<h2>Use Try statements to catch exceptions closer to where they happen</h2>

Especially without the side-files your Transformation Pack is compiled with, finding where things went wrong in your transformation pack if it fails can be a headache. Fortunately, with Try statements you can catch exceptions with your own code running in case anything fails inside of those Try statements, meaning you can use them to better pinpoint where in the code things failed at.

A Try statement is as simple as:

```
Try

Catch ex As Exception
    ErrorOccurred("your custom pinpointing text here: " + ex.ToString())
End Try
```

...and with unique messages for each one, you can search the messages using CTRL+F in Visual Basic/Studio to see exactly what code has failed.

<h1>Don't be afraid to rebuild the components</h1>

Finally, if things go wrong or aren't as intended, don't be afraid to rebuild Setup Mode Phases, Getting Started, Registry Changes, and ultimately Transformation Pack, depending on what failed. Just remember to also follow the instructions on https://github.com/dominichayesferen/Win8To7-TP-Backend/wiki/13.-Building-and-assembling-all-the-pieces-of-your-transformation-pack again to reassemble and rebuild everything once changes are made.

Making this Backend took ~140 attempts to do, so get comfortable with doing this over and over again until your transformation pack works exactly the way you want it to.

<h1>Conclusion</h1>

Once you've got a fully successful transformation pack, take out the non-vshost executable from `Win8To7 Transformation Pack\Win8To7 Transformation Pack\bin\Release`, package it up in a .zip file or whatever, and do whatever you'd like to do with your transformation pack - it's yours to release or distribute at the end of the day.