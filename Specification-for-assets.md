Goals:
- Every asset conversion "original -> new" is a task. For each asset type, a corresponding task type exists.
- The task that corresponds to a pair of assets allows easy comparison of original vs new (and is called "asset task").
- Completely new assets that aren't linked to an original are represented as conversion tasks without original.
- In-browser preview of every original and new asset, updating as the assets get updated (near realtime).
- Allow storing & sharing any additional arbitrary files for each asset conversion process (wip data).
- Any files should be linkable and downloadable for any logged in user (easy access, integration).
- Small memory footprint (there are lots of assets).
- Automatic import of all assets from the original game, creating a bunch of .

Limitations:
- Assets without a task do not exist. An asset is either an original, an overhauled or a completly new asset and always belongs to an asset task.
- Only the newest version of multiple version of a new asset will have an in-browser preview

### Folder Structure

Folder with asset file name (e.g. OLDHUT_PLANKS_01.TGA) for each asset.  
As the folder name contains ".tga", this is an asset folder, not a simple folder. The Folder has following structure:
* preview
 * file with original asset small preview (e.g. original_small.jpg)
 * file with original asset full preview (e.g. original_full.jpg)
 * file with newest version asset small preview (e.g. new_small.jpg)
 * file with newest version asset full preview (e.g. new_full.jpg)
* assets  
 Contains all new versions of the asset in original (tga) format. The new preview file will be generated  from  the newest tga file in this folder. On upload, a number will be added to each file. e.g.:
 * 001_namebyuser.tga
 * 002_anothernamebyuser.tga
 * 003_whatever.tga
* wip  
 Contains everything else the user wants to add to this task, including work-in-progress-files etc. Nothing will be renamed, nothing in this folder will be generated or otherwise used by the programm. It serves as Texture-Task-attached upload space for anything.  

<br/>
The original asset previews must be created on task creation (asset import). The new asset previews must be created whenever a new asset is being uploaded or deleted. Both previews may not be existent (original not available if it is a completely new asset).  
So presentation of previews must be designed for 4 cases. (both, only old, only new, nothing)

Loading Targa Files (TGA): https://github.com/tmyroadctfig/com.realityinteractive.imageio.tga