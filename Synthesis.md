### **What is Synthesis?**
Autodesk Synthesis is a program that can simulate a robot, the field, and (supposedly) run code on said robot. While in theory a very useful tool, in practice it is too broken and difficult to use to be helpful, though you are welcome to try.

### **How do I use Synthesis?**
## Adding joints to your robot
First, make sure that you aren't messing with the main CAD. Then, right click on the part you want to rotate. Select "Show relationships" and delete all of them. Then select "Joints" and sure its set to rotational. Click on the inner part of the wheel, and on the shaft of the thing you want it to rotate on. There is an offset tool if you want to move the wheel. If this description is insufficient there are some videos about it.
## Exporting your robot from Inventor
First open the robot model in Inventor.Then go to the environments tab. If you see a button that says "Export Robot" skip to the next step. If the button is missing, go through the troubleshooting steps. 
_# What to do if the "Robot Export" button does not appear_
_Go to file explorer, click view > options > view > "Show hidden files" then exit out of options. Go to Windows(c) > Program Files > Autodesk > Synthesis > Exporter, then locate and copy "Autodesk.InventorRobotExporter.Inventor.addin" > Go to Windows(c) > users > student > AppData > Roaming > AutoDesk > Inventor 2020 > Addins and paste the file there. Now the export button should appear._
After clicking on the export button go make sure to set the robots weight, drive train and Joints are all set correctly, and then you can finish exporting. Your robot should then show up in Synthesis
