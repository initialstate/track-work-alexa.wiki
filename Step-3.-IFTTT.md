1. Create your IFTTT account here: [https://ifttt.com/join](https://ifttt.com/join)

2. Create a new recipe

3. Click My Recipes

4. Click Create a Recipe in the top right
<p align="center">
<img width="20%" alt="trackworkifttt1" src="https://user-images.githubusercontent.com/10930201/43420837-9d464a58-940a-11e8-87b0-010b31aa4de5.png">
</p>

5. Click the blue text that says “this.”
<p align="center">
<img width="50%" alt="trackworkifttt2" src="https://user-images.githubusercontent.com/10930201/43420918-de7f4bbe-940a-11e8-9f59-5e425f3fb12b.png">
</p>

6. Search for Amazon Alexa, and then click the Alexa icon.
<p align="center">
<img width="50%" alt="trackworkifttt3" src="https://user-images.githubusercontent.com/10930201/43421000-1704051a-940b-11e8-8524-689bc5dcf281.png">
</p>

7. Select the first option that says, “Say a specific phrase.”
<p align="center">
<img width="60%" alt="trackworkifttt4" src="https://user-images.githubusercontent.com/10930201/43421076-4d5c5dc4-940b-11e8-9de0-9d93a2f74c73.png">
</p>

8. Type in the phrase that you want to trigger Alexa to start tracking your work time. I used the phrase, “clock me in.”
<p align="center">
<img width="50%" alt="trackworkifttt5" src="https://user-images.githubusercontent.com/10930201/43421185-94419560-940b-11e8-91d2-ee0c16bb93bf.png">
</p>

9. Click, “Create Trigger.”

10. Click the blue text that says, “that.”
<p align="center">
<img width="60%" alt="trackworkifttt6" src="https://user-images.githubusercontent.com/10930201/43421248-c563a7d2-940b-11e8-83d4-49115ee400e4.png">
</p>

11. Search for Google Drive and click on the Google Drive icon.
<p align="center">
<img width="60%" alt="trackworkifttt7" src="https://user-images.githubusercontent.com/10930201/43421315-0af7d34a-940c-11e8-8485-66bd9e85d4bd.png">
</p>

12. Click “Add row to spreadsheet.”
<p align="center">
<img width="60%" alt="trackworkifttt8" src="https://user-images.githubusercontent.com/10930201/43421358-2fe225de-940c-11e8-8735-419cfdda3b0e.png">
</p>

13. Here you can either create a name for your spreadsheet, and have IFTTT create a new sheet after your first trigger, or name it a sheet you’ve already created to have it add to a sheet already on your drive. We’ll make sure it goes to the right folder after the next couple of steps.

14. This part looks complicated, and it is, but all you have to do is copy and paste. All this script below is saying is, “When I use this trigger phrase with Alexa, send the date and time to Google Sheets, parse it, and when I trigger Alexa to clock me out take that parsed information and send it to Initial State.”
<p align="center">
<img width="60%" alt="trackworkifttt9" src="https://user-images.githubusercontent.com/10930201/43421462-721f1bfa-940c-11e8-81b1-f5348f288b86.png">
</p>
Paste this into the formatted row box:

`{{TriggeredAt}} ||| =IF(ISODD(ROW()), "Started", "Stopped") ||| =onEdit(IF(ISEVEN(ROW()),ROUND(((DATEVALUE(REGEXEXTRACT(INDIRECT(ADDRESS(ROW(),COLUMN()-2,4)), "\w+ \d{2}, \d{4}")) + TIMEVALUE(REGEXEXTRACT(INDIRECT(ADDRESS(ROW(),COLUMN()-2,4)), "\d{2}:\d{2}[A|P]M$"))) - ( DATEVALUE(REGEXEXTRACT(INDIRECT(ADDRESS(ROW()-1,COLUMN()-2,4)), "\w+ \d{2}, \d{4}")) + TIMEVALUE(REGEXEXTRACT(INDIRECT(ADDRESS(ROW()-1,COLUMN()-2,4)), "\d{2}:\d{2}[A|P]M$")))) * 24, 2),""))`

> Note: Big thanks to IFTTT user danamerrick. I totally used what they had done with the do button application, and added our custom Google Sheets function to it.

15. Type the folder path for your Google Sheet. For Example, the image below shows that in Google Drive, my spreadsheet will be located in a folder called Punchcard that is located in my IFTTT folder.
<p align="center">
<img width="50%" alt="trackworkifttt10" src="https://user-images.githubusercontent.com/10930201/43421600-ccd09bd2-940c-11e8-81cb-29b9f3c3f71e.png">
</p>

16. Click Create Action

**THESE NEXT STEPS ARE IMPORTANT!!!!! **

17. That was painless enough, so let’s do all of that over again. Every step will be exactly the same EXCEPT you will name your Alexa trigger phrase something like, “clock me out.” Technically, you could do this process once and name your trigger phrase something like, “Initial State Project.” However, I think having the separate phrases send data to the same sheet helps me organize my information a little better. This way when I say, “clock me in,” Alexa creates a row of when I’ve clocked in, and then when I say, “clock me out,” it will create another row for when I’ve clocked out. Once your clock in and clock out times have been received, Google Sheets will parse the data, calculate how long you worked, and send it to your dashboard!

18. Before you trigger your first clock in, we’ll need to create our custom function in Google Sheets.

> EXTRA: In my dashboard, I thought it would be cool to have my clock in and clock out times listed as well as have some text that would say if I’m currently working or not. To do this, I simply made an IFTTT recipe that tied together Amazon Alexa and the Maker Channel. When I told Alexa, “Trigger Clock Jeff In.” It not only triggered the Google Sheets recipe, but it triggered my maker channel recipe to send a message to Initial State that said, “Working Now.” I also did the same for “Trigger Clock Jeff Out,” and had it send “Not Working.” You can see how to use the IFTTT maker channel with Initial State in my Amazon Alexa Scoreboard post here[LINK].

[<< **Step 2**: Initial State](Step-2.-Initial-State) - [**Step 4**: Google Sheets >>](Step-4.-Google-Sheets)