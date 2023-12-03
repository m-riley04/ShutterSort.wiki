# Meeting 9
* Date/Time: 26 November 2023, 6:00 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: What's left to finish 
## Agenda
* Introduction/small talk
* Finish Coding 
   * Create UI layout (add draggable stack, sorting method widget, other widgets) 
* Complete testing document 
* Create user Guide 
* Closing regards
## Notes

***

# Meeting 8
* Date/Time: 19 November 2023, 5:00 PM
* Location: Discord 
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Talk about issues we are running into and how we will use Exiv2
## Agenda
* Introduction/small talk
* Issues
   * The container is not working with Exiv2, so we have to start using Visual Studio instead 
   * Exiv2 is giving us a lot of information that we don't need 
   * Some small issues with getting metadata from Sony cameras
* What to work on over break 
   * Complete the sorting methods 
   * Continue working on UI
* Closing regards
## Notes

***

# Meeting 7
* Date/Time: 12 November 2023, 7:00 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Talk about the output of the program and see where we are at with the UI
## Agenda
* Introduction/small talk
* From the past week 
   * Anchor point is about 75% done
   * 10-15% of the total UI is done
* Main points 
   * The output of the program will be three files. 1 with the sorted photos, 1 with the unsorted photos, and 1 with miscellaneous files
   * The GUI and Anchor will need their own threads so that they can run simultaneously 
* Closing regards
## Notes

***

# Meeting 6
* Date/Time: 05 November 2023, 7:00 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Review what we all worked on the past week, discuss how to start developing the UI
## Agenda
* Introduction/small talk
* Main Points
   * Focus on developing the UI so that we can start implementing functionality 
   * After we have a UI that works, we can connect it to the code we have 
   * Also need to finish up creating the anchor and sorting class
* Closing regards
## Notes

***

# Meeting 5
* Date/Time: 17 October 2023, 6:00 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Discuss the first week of programming
## Agenda
* Introduction/small talk
* Ideas/Thoughts about first week of programming
    * Progress we've made on the assigned features of the program
    * Issues we've come across
    * New ideas we've thought of to add to the backlog
* Closing regards
## Notes

***

Ideas/Thoughts about first week of programming
# Meeting 4
* Date/Time: 8 October 2023, 6:15 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Set up docker and docker container on all machines so we can get to coding
## Agenda
* Introduction/small talk
* Set up docker containers **(Ryland is the man)**
* Closing regards
## Notes
### DOCKER
Setting up our docker/vagrant environments so we can all code together without having
issues between mac and windows

***

# Meeting 3
* Date/Time: 1 October 2023, 5:00 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Flesh out the features, use cases, and get an idea of how to organize the work
## Agenda
* Introduction/small talk
* Extra credit assignment
* Explore docker containers
* Look at assigned Requirements Document
* Closing regards
## Notes
### WHITEBOARD IMAGES
<img src="https://github.com/m-riley04/ShutterSort/blob/main/assets/epics-and-features-whiteboard.jpg" width="256"/>
<img src="https://github.com/m-riley04/ShutterSort/blob/main/assets/gui-sort-priority-whiteboard.jpg" width="256"/>

***

# Meeting 2
* Date/Time: 24 September 2023, 8:00 PM
* Location: LEEP2
* Attendees: Riley, Colin, Ryland, Sam, Alex, Nicholas
* Purpose: Decide on a solid project name, and model out the project to understand the scope better

## Agenda
* Introduction/Small talk
* Generate a single name/placeholder name for the project
* Model and ideate
    * Create list of previously mentioned ideas and discuss new ones
    * Create list of potential use cases
    * Create list of potential actors
    * Create basic Use Case Model on whiteboard
* Review the Project Management Plan and turn it in
* Closing regards

## Notes
### MAIN DISCUSSION POINTS
* Team Name: CRRANkS
* Project Name: ShutterShort
* Previous Ideas
    * Using photo metadata to sort 
    * Parameters for common value metadata
    * Implement some sort of machine learning 
    * GPT 
    * Photo recognition (Snapchat AI?)
* New Ideas
    * Allow camera user to choose how to sort their photos metadata
        * By date
        * Brightness / Pixel data
        * Device / Camera
        * Average color
        * Location / GPS
        * Aperture, F-stop, ISO, focal length, etc. 
        * Flash
        * contrast
        * Auto-sort Unknown Files
        * Device detection 
    * Settings page
        * Auto-run
        * Auto-sort
    * Specific folder
        * User can make a preset of sorting options for the future 
    * **Anchor points**
        * Live sorting 
    * Sort by object / scene
    * RAW, JPEG, and PNG?
    * Save JSON user data
    * Agile System 
    * Broken into Epics
        * Break down each thing into smaller and smaller things 
        * At the end of sprint, “fully deployable” system
### EPICS
* Sorting my metadata
* Machine learning
### "Anchor Point"-Based System
* An "[anchor point](Glossary#Anchor%20Point)" is a folder/directory that the user defines to be automatically sorted in real time
    * Essentially acts as a hopper for pictures/files
    * Users can dump a heap of pictures/files into the folder without having to do anything else afterwards, making the anchor point the main point of contact for the user
    * Makes the sorting process simple and extremely fast
* Each anchor point can have it's own sorting parameter defined by the user
    * Users can edit a set of default parameters to their liking, or create custom search parameters
        * Custom search parameters can be created in the GUI of the software
    * Sub-folders are automatically created based upon the parameter chosen and based on if there are pictures that fit the certain criteria
* The software runs in the background and checks for anchor point updates after a certain time interval
    * A tray icon can be made to make it easier to re-open the main GUI and modify/add/delete anchor points
* Anchor points can be managed in a section of the GUI program
    * Can edit/add/delete anchor points
        * Deleting an anchor point does not delete the folder, it simply stops the automatic sorting entirely
    * Can pause specific anchor points
        * Pauses the live-sorting algorithm for an anchor point until the user un-pauses it


***

# Meeting 1
* Date/Time: 17 September 2023, 6:00 PM
* Location: LEEP2 Atrium
* Attendees: Riley, Colin, Ryland, Sam, Alex
* Purpose: We decided on multiple things, including a basic idea for the project, a team name, and evaluated the current roles for each team member.
## Agenda
* Introduction/small talk
* Get a solid idea for an application
    * Platform
    * Content
    * User base
    * Name
    * Other things from project management template
* Coding practices (naming rules, etc)
* Reevaluate team roles and responsibilities
* Set up GitHub repo
    * Create seperate branches
    * Backups(?)
* Team name and logo(?)
* Closing regards

## Notes
### MAIN DISCUSSION POINTS
* Project ideas
    * Web app
    * Software based
    * GUI?
    * Rylands really nice camera
* Photo editing software
* Metadata 
* Object based, video to computer screen software
    * Sorting program 
* Extension, modification date, range
* Sort photos by look using machine learning
* Open source models to create a basic AI
    * Image recognition 
* Open source models and gpt 4 
* Apples face recognition 
    * Reading the brightness of a photo and sorting based off of that
    * Reading pixel data 
* Hurdles 
    * Camera to computer
* Team names
    * Team cranks
    * Nexus 
    * Nerdy nick and code crafters

### SMALLER POINTS 
* Language
    * C++ 
* Github repo
    * Create repo and add everyone to the project 
    * Add team members portfolios to the github repo
* Roles
    * Project leader
    * Lead dev
    * Testing 
    * Documenter 
    * Developer

### FINAL THOUGHTS 
* We like the general idea of a photo sorting software application that uses some sort of photo recognition, reading pixel data and metadata
* Ryland has a camera that gives us access to information such as pixel reading and metadata
* Everyone will work on their personal profiles throughout the next week for the github repo
