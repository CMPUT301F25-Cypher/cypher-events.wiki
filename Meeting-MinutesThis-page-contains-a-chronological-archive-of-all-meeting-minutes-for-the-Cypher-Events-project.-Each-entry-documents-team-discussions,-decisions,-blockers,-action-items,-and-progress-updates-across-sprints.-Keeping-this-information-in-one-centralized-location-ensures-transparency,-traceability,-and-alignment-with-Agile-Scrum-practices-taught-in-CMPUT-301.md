This page contains a chronological archive of all meeting minutes for the Cypher Events project. Each entry documents team discussions, decisions, blockers, action items, and progress updates across sprints. Keeping this information in one centralized location will ensure transparency, traceability, and alignment with Agile/Scrum practices taught in CMPUT 301.


## October 14
**Attendees:** Vrinda, Kanav, Kabir, Tharushi  
Pratyush (on call)

- Person 1 - Backlog - Kabir  
- Person 2 - Entrant UI - Tharushi  
- Person 3 - Organizer UI - Kanav  
- Person 4 - Admin UI - Vrinda  
- Person 5 - CRC cards - Pratyush  
- Person 6 - Github setup - Manas  

---

## October 18
**Attendees:** Vrinda, Kanav, Kabir, Manas, Pratyush

- Discussed about how to display the backlog  
- Discussed about the UI and mockups and how to work on those  
- Screen mockups can change as the project goes on  
- Pratyush and Manas hopping on to CRC together as CRC is lengthy and Github isn’t that long  

---

## October 19
**Attendees:** Vrinda, Kanav, Tharushi

- Discussed UI and how to use Figma  
- Decided theme for the app  
- Minimalist black and white with a highlight colour to grab attention  
- Talked about pages needed for each category’s UI mock-ups  
- Circle back Monday evening with progress  
- Need to get it done by Monday night at the latest so that storyboard can be made and submitted on time for Tuesday evening  
- and admin IDs go straight to admin dashboard  
- make sure arrows point to buttons  
- everyone should be able to make events  
- everyone is a user  
- this limits the user to use only one device because login is based on device ID  
- add admin device IDs in firebase/hard coded  
- every event needs to have a QR code accessibility  
- can make replacement application necessary - it is optional right now  
- are notification going to come on your phone rather than in the app?  
- merge organizer and user profiles in admin dashboard  
- can export as svj and import into xml files directly  

---

## October 21
**Attendees:** Tharushi, Vrinda, Kabir, Manas

- PP 3  
- have to do half the user stories  
- will have a demo after this lab  
- preferably go user story wise and one person will that story’s front and back end  
- ideally someone should be constantly working on the project  
- documentation  
- can do javadoc  
- every class should have comments  
- test case  
- for every single user story  
- write the user story in comments and then the test case (implementation not necessary)  
- don’t test altogether at the end  
- uml  
- for every class with every variable and every method  
- backlog  
- update as you go  
- assign them to people for clarity  
- constant communication about what you’re working on  
- update storyboards and mockups according to what your app can do  
- sprint planning  
- over the next week assign stuff to everyone  
- ideally sprint plan every week  
- tell nina which US we will be covering for part 3  
- feedback about current storyboard  
- dont need username password  
- need to set up device ID  
- predefine admin IDs - us 6 and nina  
- no separate log ins  
- if not a first time user go straight to entrant dashboard  
- first time users go to sign up page  
- and admin IDs go straight to admin dashboard  
- make sure arrows point to buttons  
- everyone should be able to make events  
- everyone is a user  
- this limits the user to use only one device because login is based on device ID  
- add admin device IDs in firebase/hard coded  
- every event needs to have a QR code accessibility  
- can make replacement application necessary - it is optional right now  
- are notification going to come on your phone rather than in the app?  
- merge organizer and user profiles in admin dashboard  
- can export as svj and import into xml files directly  

---

## October 28
**Attendees:** Vrinda, Kanav, Manas, Kabir, Pratyush, Tharushi

- go on discussion forum about the qr code  
- discussed progress  
- divided work  
- made git branch  
- don’t need to make another branch necessarily just solve the conflicts that arise as we go  
- assigned user stories  
- look over the example git setup nina sends  
- project demo will be in the week after reading  
- go through user stories on the app  
- the code can be asked about if it looks sus so be smart about ai use  
- demo on nina’s laptop  
- just for the team not for the whole class  
- keep updating story boards as we go  
- set up firebase as soon as manas starts the set up  
- need firebase for any user stories  
- dont forget documentation and tests  

---

## November 3
**Attendees:** Vrinda, Kabir, Manas, Kanav, Pratyush, Tharushi

- kabir vrinda pratyush - user  
- kanav tharushi - organizer  
- manas - admin  
- manas might take kabir’s help for admin  
- select 4 user stories per person and have 1 done by tomorrow’s lab  
- excel sheet on discord - add your name to the user stories you’re doing  
- go to project board and add your name once the user story is done  
- tell manas so that he can add it to the CI  
- make a custom branch for yourself and once it passes test then push to dev  
- manas will send picture on workflow  

---

## November 4th
### Part 4
- deliverables are mainly just expanded  
- code base - all user stories  
- documentation - comments, javadocs  
- test cases - for user stories  
- uml  
- backlog - update as you go  
- storyboards - update as you go  
- demo - to the whole lab  
- try and come a day or two before to try it on the projector  
- have a video incase emulator fails  
- less than 4 minutes  

### Part 3
- progress  
- coding  
- branches  
- not completed all 23 user stories  
- NEED TO UPDATE BACKLOG ON GITHUB!!!!!!!!!!!  
- add labels for priority  
- also assign people on it  
- in progress, done etc.  
- halfway release  
- sprint planning  
- cannot use minutes as sprint planning  
- name, task, deadline format  
- put it up on wiki  
- app update  
- might be cooked  
- firebase  
- NEED THIS DONE EOD TODAY  
- ideally person working on the user story should write the tests for that user story  
- do description of the test  
- uml  
- when you make a user story, you would have made a fragment  
- try and update it to uml asap and then can update a bigger class like mainactivity at the end as that will keep changing till the end of the part 3  

---

## November 18th
**Attendees:** All 6

- nina’s suggestions for workflow  
- all communication to stay on the server nina is on  
- communicate all steps on the server  
- text “im working on this” on server  
- pull from main to your branch  
- fix merge conflicts yourself  
- write code for user story  
- commit to your branch  
- make your pull request  
- get one other person to review your pull request  
- merge it to main  
- fix merge conflicts yourselves  
- text on discord that you’re done  
- can reset github flow to have a different branch for every component instead of personal named branches  

### demo
- add nina to firebase as collaborator and delete from firebase data  
- need to add send invitations part because right now it is going directly to accepted.  
- update profile  
- works fine  
- delete profile  
- the app should still work even if profile is deleted  
- up to us if we want to have a sign up page after deleting or not  

### notifications
- logic for notifications is not set up yet  
- selecting another user  
- logic for notifications is not set up yet  
- can also do through the event details page as well  

### total entrant for the event
- have the code but not connected to ui  

### sign up for events
- works fine  
- identifiable by device id  
- when you login, you are identified by device id on firebase  

### images
- can be uploaded to firebase  

### admin
- not integrated into UI yet  

### tests
- working on it  

### feedback for part 3
- labels on product backlog  
- update github wiki  
- finish the user stories 13/23  
- documentation  
- comments  
- javadocs for the comments  
- test cases  
- good  
- add some comments regarding user story  

### uml
- pretty small  
- should have every single class with functions and variables  

### backlog
- UPDATE WITH TAGS  

### story board
- looks good  

### sprint planning
- together in meetings now  

### tool use
- WIKI AND BACKLOG ON GITHUB  

### rundown for part 4
- user stories  
- all of them  
- everyone will have their own stories  
- implement front, back, code, xml everything yourself  

### demo
- in front of the lab  
- exactly 5 mins  
- very strict on time  
- 3 min presentation  
- 1 min setup  
- last 1 min might be cross questioning  
- ask about implementation  
- ask about code  
- how did you come up with the idea of ____?  
- BE PREPARED  
- want to see whats cool about your app and important  
- professors will most likely be here  
- relative quality - used to differentiate between normal apps and extraordinary apps  

---

### VRINDA
- will check pull request from kanav and push to main  
- notifications  
- selected/not selected  
- want notifications/dont want notifications  
- backlog update  

### KANAV
- integrate kanav, vrinda and tharushi’s code into the main app and push to your branch and create pull request  
- lottery system  
- would need to add status of entrant for each event  
- status can be different for every event  
- separate lists for waiting, approved, cancelled  
- 1.5.1  

### THARUSHI
- uploading posters  
- QR code  
- every deliverable except for UML  

### MANAS
- admin work  

### KABIR
- admin work  

### PRATYUSH
- 1.5.4  
- 2.6.2  
- 2.6.1  
- 2.6.3  

---

## November 25th
**Attendees:** all 6

- 8 remaining user stories  
- move entrant to cancelled events list if they reject it  

### demo
- 1 min set up  
- 3 min presentation  
- 1 min questions  
- how to show all 3 profiles - users, admins, organizers  
- figure out how to switch between devices  
- PRACTICE PRESENTATION  
- have to stay for all 3 hours of the demo  
- explain the crux of it not all the user stories  
- from the perspective of those users  

### sprint planning
- vrinda  
  - test files  
  - uml  
  - resolve merge conflict  
  - 1.1.4  
  - ui with tharushi  

- kanav  
  - 2.2.2  
  - 2.2.3  

- tharushi  
  - ui with vrinda  

- kabir  
  - 1.5.3  
  - wiki  

- manas  
  - 2.2.1  

- pratyush  
  - 1.1.2  

- everyone do their own javadocs comments and tests  
- 2.6.4  
- when they are in accept or decline stage, the organizer can remove the entrant as they havent signed up yet  
- go to backlog and excel sheet and go over what you’ve been assigned for this week and assign it to yourself on the backlog  
- saturday come to etlc to practice the demo presentation  
