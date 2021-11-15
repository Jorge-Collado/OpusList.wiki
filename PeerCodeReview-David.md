* Case #1 -> Clone and build 
* Description -> Build the project. Clone the github repository to a local folder. Open the project in NetBeans. Clean and Build.
* Expected output -> BUILD SUCCESSFUL.
* Actual output -> BUILD SUCCESSFUL.
* Pass -> Yes


***


* Case #2 -> Read
* Description -> Load the data from obres.json and show them in the UI. The JList is a JList<Obra>
* Expected output -> The data of every obra is shown in a line of the JList
* Actual output -> The data of every obra is shown in a line of the JList
* Pass -> Yes



***



* Case #3 -> Insert with image.
* Description -> Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.
* Expected output -> A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
* Actual output -> A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
* Pass -> Yes


***


* Case #4 -> Insert with image.
* Description -> Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.
* Expected output -> A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
* Actual output -> ImageIOException
* Basically the program cannot create an imageStream because this scenario isn’t contempleted
* Pass -> No


***



* Case #5 -> Launch Update dialog with double click.
* Description -> In the main view, double click an item.
* Expected output -> The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
* Actual output -> The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre
* Pass -> Yes


***


* Case #6 -> Launch Update dialog from menu and search an item.
* Description -> Launch Update dialog. Insert a valid registre number in the search TextField.
* Expected output -> The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
* Actual output -> The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre
* Pass -> Yes


***


* Case #7 -> Launch Update dialog from menu and search an item.
* Description -> Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.
* Expected output -> An info message appears.
* Actual output -> An info message appears
* Pass -> Yes


***


* Case #8 -> Test Update.
* Description -> From the Update dialog with valid data, modify any info. Click Update. Click Save.
* Expected output -> The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
* Actual output -> Error because he wrote a wrong variable name in the setter of register
* Told him and it was fixed in 2 minutes
* Once fixed that the code worked correctly 
* Pass -> Yes


***


* Case #8 -> Test Update.
* Description -> From the Update dialog with valid data, modify any info. Click Update. Click Save.
* Expected output -> The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
* Actual output -> Error because he wrote a wrong variable name in the setter of register
* Told him and it was fixed in 2 minutes
* Once fixed that the code worked correctly 
* Pass -> Yes


***


* Case #9 -> Test Delete.
* Description -> Open the delete dialog. Select an Obra from the ComboBox. 
* Expected output -> A ComboBox<Obra> shows all the obras. 
* Actual output -> A ComboBox<Obra> shows all the obras.
* Pass -> Yes


***


* Case #10 -> Test Delete button.
* Description -> With a selected Obra, press Delete. Press Save.
* Expected output -> When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.
* Actual output -> When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted
* Pass -> Yes


***


* Case #11 -> Multiple inserts, deletes and updates
* Description -> Inserted, deleted and updated some Opus
* Expected output -> The changes are reflected in the json file and in the image folder when we press the save button
* Actual output -> It reflects the changes on the app and the  list but no in the json
* Pass -> No


***


* Case #12 -> Deleting an image without saving
* Description -> Tried to delete an image and then closing the app without saving
* Expected output -> When we reopen the app the image still there
* Actual output -> The image is removed from the list and the folder
* Pass -> No