**Meeting Details:**

    Held at 7:30pm on 2021-02-25.
    Arash was away
    Goal was to hold an hour meeting, actual meeting took 32 minutes.
**Sprint Length:**

    12 Days / velocity of 1 week of tasks
    2021-02-16 until 2021-03-08

**Sprint Goals:**
     Now that our team has experience using Android Studio the goal of this weeks sprint its time to update some more functionality. After finishing up our last week's tasks: Nick and Danish will look into firebase uploads: Jacob, Michael, and Arash will work on implementing a tag feature.
    We are overall picking only two new tasks to do for this sprint since it will be short and we have some bugs to fix from our last sprint. 


**Fixing Last Sprints Tasks:**

**Tech Story: update system to version 28**
Due to the issues Nick and Michael faced last week we need to make sure that the project up to speed running version 28 of android. 

**As a user, I would like to filter my search queries to find a specific sound recording**
Nick and Michael will continue to work on this task together. The like clause needs to be fixed within the DBhelper, and the other SQLite clauses need to be added for date and file size. The Calendar object is depreciated and producing incorrect date formats as well. Jacob had some design recommendations to go over, specifically improving the file size selector. 

Check for Completion: Each sub filter, text, date, file size should work independently and together. 

**As a user, I would like to be able to recover deleted files, so that I could retrieve files that I accidentally deleted.**
Arash has completed this task, but we did not have enough time to test it before merging with the development branch. Danish will be helping out.

Check for Completion: Make sure files move folders by checking the file manager, Make sure the database updates using the SQL debugger. 

**As a student I would like to be able to record for long amounts of time.**
Jacob will be testing recordings for long amounts of time. Nick will teach him how to monitor the ram usage in android studio in case the program fails to handle memory for long recordings gracefully.

Check for Completion: Testing should show restraints of long recordings, details will be used for future stories. 

> We will merge these changes into development first before moving on to other tasks (Since we are just testing length well do this too). All members will help with these tasks until we test and commit. These will be our main tasks:

------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------
**As a “user”, I would like my sound recordings to be stored up to the cloud, so that I could have backup data stored.**
Danish will be working on this task. It will be about copying the table structure to a firebase server and uploading recordings from the device to the firebase server. The firebase database will need to store the user's mac address, whether the file is private, a link, and the file itself on top of what's normally stored. Danish will be breaking down the task as he does some more research.

Check for Completion: Nick and Danish will check if the file is being uploaded to firebase correctly. 

**As a student, I would like to add tags to all my recordings so that I can differentiate my recordings between classes**
These tags will appear once per recording in the file viewer. They will be applied with a long hold to “add tag” or “remove tag”. Arash, Micheal, and Jacob will be working on this task. From the last sprint: Jacob has experience with the UI, Micheal has experience with the android studio designer, and Arash has experience with the database and connecting it to UI.

Check for Completion: Tags are always visible on file viewer cards. The user is able to correctly add and remove tags from the cards. UI is straightforward and easy to use.

------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------

>If we have additional time we will implement the following task:

**As a "user", I would like to download my sound recordings from the cloud so I can retrieve my back up data**
Danish will be working on this task. It will be about copying the table structure to a firebase server and uploading recordings from the device to the firebase server. The firebase database will need to store the user's mac address, whether the file is private, a link, and the file itself on top of what's normally stored. Danish will be breaking down the task as he does some more research.

Check for Completion: Nick and Danish will check if the file is being uploaded to firebase correctly, and that the generated link works with downloading. 