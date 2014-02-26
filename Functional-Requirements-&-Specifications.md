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
- show tasks that wait for this task and tasks this task waits for to complete

Functionality for general tasks:
- link two tasks together ("waiting for" relationship)
- assign any member to any task
- change of a task should notify the assigned team member, if he does not change the task himself
- (only) used tags should be offered to the editing user when he wants to add a tag
- It should be possible to use one title for multiple tasks, but the user should be warned when he tries
- add comment to any task and remove own comments.

Additional functionality for model and texture tasks:
- original file download (original file format)
- new file upload, all new uploaded files get stored (asset versioning, wip file format), original file name and upload date gets stored.
- all versions of new uploaded files can be downloaded or erased (asset version control)
- quick operation for deleting all new files apart from the newest
- quick operation for downloading newest

Additional information for texture tasks:
- original texture preview
- new texture preview (if exists)

Additional information for 3D model tasks:
- texture tasks with textures which are used by this model
- original model preview (if possible)
- new model preview (if exists and if possible)

Additional functionality for 3D model tasks:
- link model task to texture tasks
- notify assigned users on texture status changes
- specific completion stati which make sense for 3d models (this also means specific filters)

### Notifications
- If task status changes to DONE, all users get notified (public notification)
- Notify all users about any comments on any task (public notification)
- Admins can acticate a big permanent custom message for all users for special technical announcements (e.g. downtimes for new application version rollouts)
- Notify users if there was a change at the tasks they are assigned to
- Users get hint if they have "unread" notifications, and can mark single/all as unread
- Users can switch off public notifications

### Automatic asset import

## Low Priority
### Task/Asset Management
- multiple assigned team members