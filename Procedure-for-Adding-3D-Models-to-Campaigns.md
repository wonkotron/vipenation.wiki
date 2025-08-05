## Scope
This article describes a basic process for adding a static *Model* to Falcon BMS for use as a *Feature* at an *Objective* in a *Theater* for use in *Campaigns*.

The following is not in scope:
* 3D Modeling workflows and tools (i.e. Blender, Falcon BMS Blender Plugin)
* Falcon BMS 3D Modeling standards
* Development techniques for minimizing maintenance on modifications to existing theaters

## Concepts
* Objective:  A location in the *Theater* that contains a set of *Features*
* Feature:  An object at an *Objective*
* Campaign:  The campaign save file (.CAM)
* [Model (BML V2 Format)](https://github.com/BenchmarkSims/bms-blender-plugin/blob/main/docs/Manual/MANUAL.md#3-modeling-for-falcon-bms)

## !!! WARNING !!!
Modifying Falcon BMS databases comes with many pitfalls which will corrupt your installation.  Make backups and proceed with caution.

## Prerequisites
* An existing Falcon BMS 3D model (*.bml, Parent.dat, Materials.mtl, *.dds, etc.)

# Procedure
### Add the **Model** to the **Theater**
1.  Navigate to `\Falcon BMS 4.38\Data\Add-On [TARGET THEATER]\Terrdata\objects\Models`
1.  Sort by name and note the highest number (e.g. 5659)
1.  Copy the directory containing your Falcon BMS 3D model data to the `Models` folder
1.  Rename this copy to the highest number + 1 (e.g. 5660)
    * NOTE:  In this example your model would be located at:

        `\Falcon BMS 4.38\Data\Add-On [TARGET THEATER]\Terrdata\objects\Models\5660`
    * NOTE:  Models do not need to be in sequence.  Proceeding with model #6000 works in this example.
    * **CAUTION**:  What you choose here may introduce a maintainability issue when BMS or the target theater updates

### Add the **Model** as a **Feature**
1.  Launch the `Falcon BMS Editor`
1.  Select the `Objective Data` tab
1.  Select the `Features` tab
1.  In the `Options` menu, select `Unused/unfinished items`, then check both `List unused/unfinished items` and `Only show unused/unfinished items`
1.  Select an unused Feature and note its `CT Index`
    * **CAUTION**:  What you choose here may introduce a maintainability issue when BMS or the target theater updates
1.  Set the Feature Data
    ![Feature Data](_content/proc_3dm_1.png)
1.  Click CT Data (Class Table Data)
1.  Set CT Data
    ![CT Data](_content/proc_3dm_2.png)
1.  Click Save, then close CT Data
1.  Click Save, then close Feature Data

### Add the Feature to the Objective
**NOTE**:  This method uses Falcas' Mission Commander, which is a deprecated tool as of Falcon BMS 4.38.
1.  Open Mission Commander
1.  Open target *Campaign* save file
1.  Find a target objective (e.g. an airbase)
1.  Right click the objective and select `Open Editor`
1.  At the bottom of the `Features` list, click the empty space and then click `Insert`
    * **CAUTION** There may be a 255 feature limit in each Objective
1.  Select your feature from the list, click `OK` then click `OK` again in the `Feature Entity Data` window
1.  Select your feature from the Objective's `Features` list, then click `Edit Feature Entity Data`
1.  Set the heading and X, Y, and Z offsets, then click `OK`
1.  In the `File` menu, click `Save to Database`, then click `OK` in the confirmation dialog box
1.  Close the Editor
1.  In Mission Commander, in the Extra menu, click `Re-load Database`
1.  Right click on the target objective and select `View`
1.  Ensure the `Show All` checkbox is checked
1.  Verify your feature can be found in the table of features
1.  In the `File` menu, click `Save`
1.  Load the campaign in Falcon BMS and fly around the target objective to verify your model appears as expected
    ![Flight](_content/proc_3dm_3.png)