UPBS uses a UXF version based on it's 2.4.3 release, which may not be ideal for all developers. This guide is designed to assist in with a few specific cases where developers want to merge UPBS modifications to other UXF versions, but the techniques are broadly generalizable. To demonstrate the merging process, I'll be using [WinMerge](https://winmerge.org/?lang=en).
## A pre-existing project with UXF already installed
1. From the latest release or current source code, locate the UXF folder at `Assets/UXF`
2. Open WinMerge and click `File > Open`
3. For the first folder, browse to the UXF folder from the downloaded UPBS source. For the second, browse to the path of your project's UXF folder. Hit Compare.
![Winmerge Open Dialogue](https://github.com/xmarshall39/unity-playback-suite/blob/master/docs/UPBS/Wiki_Images/WinmergeOpen.PNG)
4. Navigate to any changed files and double click to begin a merge.
5. There are a few files where UPBS makes deliberate changes to UXF source code: `Trial.cs`, `DataHandler.cs`, `MiniJSON.cs`, and `Tracker.cs`. Those changes (as shown below) must be preserved. Often using the "Copy to Right" command will suffice.

![Screenshot of Trial.cs merge](https://github.com/xmarshall39/unity-playback-suite/blob/master/docs/UPBS/Wiki_Images/TrialMerge.PNG)


![Screenshot of DataHandler.cs merge](https://github.com/xmarshall39/unity-playback-suite/blob/master/docs/UPBS/Wiki_Images/DataHandlerMerge.PNG)


![Screenshot of MiniJSON merge](https://github.com/xmarshall39/unity-playback-suite/blob/master/docs/UPBS/Wiki_Images/MiniJSONMerge.PNG)


![Screenshot of Tracker.cs merge](https://github.com/xmarshall39/unity-playback-suite/blob/master/docs/UPBS/Wiki_Images/TrackerMerge.PNG)
[For this one, only merge the UXFDataType diff highlighted red]


6. Now that UPBS changes have been copied, you can begin merging all other UXF changes into your project if desired.

    a. If your project's version of UXF is *newer* than the version used in UPBS, then you can likely ignore all other differences.

    b. If your project's version of UXF is *older* than the version used in UPBS, then you can likely use "Copy to Right" on all other differences

## A UPBS-Integrated project seeking to upgrade/downgrade UXF versions
1. Acquire your target version of UXF from their repository
2. Open WinMerge and click `File > Open`
3. For the first folder, browse to the UXF folder you just downloaded. For the second, browse to the path of your project's UXF folder (likely `Assets/UPBS.Package/UXF`). Hit Compare
4. Merge all changes using the "Copy to Right" command except those highlighted in the above section