Definitions:  
**original asset** = An original 3D model or texture from the game in usable format (ASC, 3DS, TGA).  
**new asset** = a file containing the overhauled asset in WIP file format (BLEND, PSD, etc.).
 
### Task/Asset Management
Multiple task types including "texture", "3D model" and "general" with type specific funtionality.

Information per general task:
- title to identify the task easily
- detailed task description (not required)
- author, date of creation
- comments
- assigned team member (not required)
- priority of the task
- completion status
- multiple tags/labels per task
- show the tasks that wait for this task and show the tasks this task waits for

Functionality for general tasks:
- link two tasks together ("waiting for" relationship)
- assign any member to any task
- change of a task should notify the assigned team member, if he does not change the task himself
- (only) used tags should be offered to the editing user when he wants to add a tag
- It should be possible to use one title for multiple tasks, but the user should be warned when he tries
- add comment to any task and remove/edit own comments.

Additional functionality for model and texture tasks:
- original file download (original file format)
- new file upload, all new uploaded files get stored (asset versioning, wip file format), original file name and upload date gets stored.
- all versions of new uploaded files can be downloaded or erased (asset version control)
- quick operation for deleting all new files apart from the newest
- quick operation for downloading newest

Additional information for texture tasks:
- original texture preview
- new texture preview (if exists)
- model tasks which use this texture

Additional information for 3D model tasks:
- texture tasks with textures which are used by this model
- original model preview (if possible)
- new model preview (if exists and if possible)
- screenshots

Additional functionality for 3D model tasks:
- link model task to texture tasks
- notify assigned users on texture status changes
- specific completion stati which make sense for 3d models (this also means specific filters)
- screenshot upload/download/removal

### Notifications
- If task status changes to DONE, all users get notified (public notification)
- Notify all users about any comments on any task (public notification)
- Admins can activate a big permanent custom message for all users for special technical announcements (e.g. downtimes for new application version rollouts)
- Notify users if there was a change to a tasks they are assigned to
- Users get a hint if they have "unread" notifications, and can mark single/all unread notifications as "read"
- Users can switch off public notifications

### Automatic asset import
Model und texture tasks usually are created via original asset import. Its also possible to create a completely new asset without original. All original asset must lie in a specific file directory (which is specified in the applications settings file). This directory can only be modified by hand (ftp). 
The application will copy the asset directory structure to another place (for new assets), but not the original assets themselves. It will not sync changes, so original assets which are moved may break things.
The admin has the following options:
- Delete the new assets and create a new directory structure copy fro new assets.
- Delete all general OR model OR texture tasks (for fresh setup, with warning!). This will not delete any directories, only the tasks and their links to the original asset files and the new assets directories.
- Import textures or models from a directory. He can choose a subdirectory of the original asset super directory. The application creates the tasks and links them to the original assets as well as to the copied directories, where it will place new assets and task data (like new files uploaded into the task). It will also save the original assets file name in its task data.
- If there already exists data in the new asset directory, this data will be available in the created task immediatly.
- Sync tasks with missing assets. The application, which has the original asset file name in every task, will check all asset paths and if a path does not exist, search for the asset file name (and/or the new asset directory, which has the same name) in the appropriate superdirectory.

### Persistence
The application will persist the following data as human readable XML once in a while. The autosave frequency can be set in the applications settings file. An admin can also save manually or create a backup, which will not be overriden on a new save operation.
The directory for new assets and old assets will not be saved or backuped by the application, this needs to be done by hand, if necessary.
- all task data for all tasks (no assets/files included, only links the them)
- user profiles and settings for each individual user (filter settings, notifications, etc.)

### Team/User management
- The admin can add/deactivate/activate users and change their username. When a user is added/reactivated, the application will tell the admin an initial password, so the admin can forward the password to the user.
- Only a user can change his own password
- Passwords are saved by the application as hash via standard encryption lybrary
- Users cannot be removed completely, as they are needed as author/assigned object for comments and tasks.

### Usability
- Task list should have a detailed and a small display mode.
- On click a tasks display mode should change to super detailed.
- The technical admin notification should be the first thing a logged in user always sees.
- UI should be appealing and functional.
- User should be able to switch between easy and detailed task search.


## Low Priority
### Task/Asset Management
- multiple assigned team members
- general file upload/download
- quick links with target preview in comments/details (e.g. task)

### model / texture tasks
- automatically parse 3d models for used textures

### Usability
- in-site tutorial