A Short instruction written without access to eclipse (while having some spare time on my vacation)

The first thing you want to do is to create your own protocols (that is a template of structures and criteria). This is done though "adminsite" which you can access either from the script by clicking on the button "edit" in the right upper corner, or from the application click "edit" and then "databases and script" in the menu in the upper right corner. If you go thought the script you will automatically start with your script database (of templates) but if you use the application which may handle more than one database you must first open the database of interest (can also be from "adminsite" itself). I recommend to use the script first (even though it wont do uncertainty plans).

In case you have removed script access to "adminsite" you must resolve this by open the database with application and then once go on edit/database and script/ then go on options/script config/allow script to enter adminsite/ (this is also the place where you can turn off the ability to enter adminsite)

# Create protocols/templates
In "AdminSite" the window is divided into three areas, the first is protocol, the second is structures and the third is criterion. Add a protocol; as an example, make sure its a single plan and not a plan sum, name it "mam sin", the dose per fraction is 2.67 and fractions are 15. Then click add protocol, it should get added in the protocol list and get selected. Now move over to structures and type in "body", then click the add button under it. It should be added and selected in the list of structures for the selected protocol. Then add a criterion; select a type, dose, volume and priority. volume and dose alternates from relative to absolute values by the boxes. The priority will be used only for sorting purposes (it will run fine even if you put 1 on every single criteria). Now hit the save button and then close the "AdminSite". close the script and start it over again or reopen the database of interest. 

If you your plans are named in a fashion like "P1_1 mam sin" (where P1_1 is a prefix you may remove these by going into (Options- Database config - set prefix length , in this case set it to 4), remember to save.



# Run script
You must have a plan selected and active (drag it out) in eclipse, go to tools, scripts, select this script and press run. You can select what protocol (template) to use in the upper left corner.

If you continue with the example of the protocol "mam sin" (as we created from "AdminSite") you should now be able to evaluate plans according to this newly created protocol. If your selected plan is named mam sin (or P1_1 mam sin and you removes a prefix of 4) and have a planed dose per fraction of 2.67 Gy for 15 fractions it should now be automatically selected by the script or the application and if you have a structure called body it should have been evaluated. If you don't have this structure in the plan click on "body" in the grid and tell the script what structure in your plan "body" represents.

# Run Application
After placing it on a computer with eclipse installed run this application. Once inside open a database (of templates), the text "template database loaded" should get green once completed. If you want to create a new database for some reason go to "AdminSite" by going on edit/database and script, once inside "AdminSite" go on Open/create new database, then add what you want and remember to hit save. Then select what protocol (template) you want to investigate patients according to in the right upper corner, once selected it should be indicated by the text "template protocol loaded" becoming green. 

Now we just want to get to our patients, it is recommended to create a text file containing a one patient per row. Dont use the filter option and instead open this list from the application from the open list button. (of course you can use the filter but if you just started dont, or you may just type on the social security number of your patient in the textbox and not even use a list the first time)

Then click "GO", the Application will now open all of these patients and try to see if anyone of them have a plan matchning the template and if so evaluates it. The matching is done in the same manner as the script so if you are new its a good idea to try the script and see if it works for the patients you intend to run through the application.
