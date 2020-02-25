# **What is Synthesis?**
Autodesk Synthesis is a program that can simulate a robot, the field, and (supposedly) run code on said robot. While in theory a very useful tool, in practice it is too broken and difficult to use to be helpful, though you are welcome to try.

# **How do I use Synthesis?**
## Adding joints to your robot
 In order to have turny things, like wheels, work in synthesis you first have to install joints on the robot CAD.First, make sure that you aren't messing with the main CAD, and instead your own copy of it. Then, right click on the part you want to rotate. Select "Show relationships" and delete all of them. Then select "Joints" and sure its set to rotational. Click on the inner part of the wheel, and on the shaft you want it to rotate on. There is an offset tool if you want to move the wheel. If this description is insufficient there are some videos about it.
## Exporting your robot from Inventor
First open the robot model in Inventor.Then go to the environments tab. If you see a button that says "Export Robot" click on it and continue. 

Trouble shooting for missing export button
_Go to file explorer, click view > options > view > "Show hidden files" then exit out of options. Go to Windows(c) > Program Files > Autodesk > Synthesis > Exporter, then locate and copy "Autodesk.InventorRobotExporter.Inventor.addin" > Go to Windows(c) > users > student > AppData > Roaming > AutoDesk > Inventor 2020 > Addins and paste the file there. Now the export button should appear._

After clicking on the export button, click on drive train layout and set your drive train to basic, unless you have one of the other drive trains listed. Click on drive train weight and set the weight. Click on edit joints and make sure all your wheel joints are set to drive train and their proper side. Then finish the export and the robot should appear in synthesis.
### Why does my robot only have 5 wheels in synthesis when I installed 6 joints?
To be honest we were never able to fix this, you may just have to live with it. We think it may have to do with not having a premium Autodesk account or something, and therefore having a limited number of joints, but this is unconfirmed.

## Getting fields to work in synthesis.
Fields are very useful as they allow you to test you robot in the place they will actually compete. However, Autodesk has unfortunately removed the export environments feature from Inventor. Luckily, they have created their own fields that work in synthesis, including each years game field. You can find these by looking up "Synthesis field library". Download the field you want and then put it in Windows(C:) > Users > Student > AppData > Roaming > Autodesk > Synthesis > Fields (Make sure you have hidden folders enabled in file explorer). Then click "change field" in synthesis and it should appear.

##Code emulation
While in theory, code emulation is one of synthesis's best features, we haven't been able to get it to work. Perhaps by the time you are reading this it is fixed, but as of right now we do not know of a way to make it work.
