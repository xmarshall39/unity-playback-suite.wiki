# Intro
Scripting behavior for Playback Trackers (i.e. members of the PBTracker class) can be one of the more technical and time intensive parts of UPBS setup. For experiments performing any simple changes in visual stimulus, a series of common use-case PBTracker types have been created:
* PBPositionRotationTracker
* PBScaleTracker
* PBColorTracker
* PBCameraTracker (mandatory)
* PBSkinnedMeshTracker

---

**Note:**
These pre-existing trackers can be freely edited to better suit an experiment's needs. For example, field of view data can be scripted into the PBCameraTracker by adding code for an additional row of data. However, removing data or code from these classes may break the provided examples.

---
# PBTracker Creation

1. Create a new C# script that inherits from PBTracker (not UXF's Tracker class)
2. Create two more C# scripts that we'll populate later. Name them in way that logically relates them to the `PBTracker` you just created

	* A script inheriting `PBFrameData`

	* A script inheriting `PBReflection`
	
Note: Visual studio's intellisense will generate text unimplemented functions. We'll be going over each individually, but this can be handy for saving time here

3. override FrameDataType and have it return an instance of the FrameData you just created
4. Override ReflectionType and have it return it the Type of the reflection you just created
5. Override the MeasurementDescriptor getter to return the base descriptor with a code for this tracker type appended to the end.

	* You're free to define this code anywhere. Default trackers define their code in the UPBS Constatnts.cs
6. Override the UXFDType getter. If you wish for an instance of this tracker to be mandatory, return the PBMandatory enum value. Otherwise, use AdditionalTrackers
7. Override `GetCurrentValues()` and implement the same way you would for UXF
