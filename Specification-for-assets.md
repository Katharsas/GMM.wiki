### Goals
- Every asset conversion "original" to "new" is represented as by a task. For each asset type, a corresponding task type exists. Every such task is called "asset task".
- An asset task allows easy comparison of its original vs. its new asset.
- Creation of a completly new asset is represented as asset tasks too, but with missing original.
- Show in-browser previews of every asset, updated as soon as the asset gets updated.
- Allow storing & sharing any additional arbitrary files for each asset conversion process.
- Any files should be linkable and downloadable for any logged in user.
- Avoid using too much disk space (there are a lot of assets, and they aint small).
- Automatic import of all assets from the original game, creating a bunch of.
- Original assets are only read, never written, and stored in a seperate folder than new assets (allowed to be read-only), because there is no reason for them be changed by the GMM.

Limitations:
- Assets without a task do not exist. An asset is either an original, an overhauled or a completly new asset and always belongs to an asset task.
- Only the newest version of multiple version of a new asset will have an in-browser preview

### Folder Structure
## test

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