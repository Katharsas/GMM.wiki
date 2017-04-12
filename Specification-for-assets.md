## Warning
Some contents of this page are outdated, because of the new SVN Integration for asset versioning feature.
Changes to this specification can be read about here (german):  
https://github.com/Katharsas/GMM/blob/master/doc/VCS%20Integration.txt

When the SVN integration is finished, this page will be updated. 

## Goals
- Every asset conversion "original" to "new" is represented as by a task. For each asset type, a corresponding task type exists. Every such task is called "asset task".
- Creation of a completly new asset is represented as asset tasks too, but with missing original.
- An asset task allows easy comparison of its original vs. its new asset:
- Show in-browser previews of every asset, updated as soon as the asset gets updated.
- Allow storing & sharing any additional arbitrary files for each asset task.
- Any files should be linkable and downloadable for any logged in user.
- Avoid using too much disk space (there are a lot of assets, and they aint small).
- Automatic import of all assets from the original game, creating a bunch of asset tasks.
- Show dependency of a 3D model on its textures for every texture/model.
- Original assets are only read, never written, and stored in a seperate folder than new assets (allowed to be read-only), because there is no reason for them be changed by the GMM.

Limitations:
- Assets without a task do not exist for the GMM. Assets always belong to an asset task.
- Only the newest version of multiple versions of a new asset will have an in-browser preview.

## Realization: Folders
#### Original assets

The original asset folder just contains an arbitrary folder structure filled with all the textures and meshes from the original game in original file format (.tga, .3DS).

#### New assets

The new asset folder is a copy of the original asset folder structure with folders instead of assets. E.g. an original asset my be available at path "original/textures/misc/OLDHUT_PLANKS_01.TGA".

A corresponing new asset folder could be "new/textures/misc/OLDHUT_PLANKS_01.TGA". Note that "OLDHUT_PLANKS_01.TGA" is a folder here, not a file (called "new asset folder"). The part of the path that matches the original is the "asset path", which is "textures/misc/OLDHUT_PLANKS_01.TGA" in this case.

An asset folder has the following structure:
* preview  
  Contains the files used for in-browser previews (images and JSON 3D models).
 * preview of corresponding original asset (e.g. original.png)
 * preview of the newest new asset (e.g. newest.png), updated on new asset upload
* assets  
  Contains all new assets that were uploaded by a user. On upload, a number will be added to each file. e.g.:
 * 001_OLDHUT_PLANKS_01.TGA
 * 002_OLDHUT_PLANKS_01.TGA
* wip  
 Contains everything else the user wants to add to this task, including work-in-progress-files etc. Nothing will be renamed, nothing in this folder will be generated or otherwise used by the programm. It serves as asset-task-attached upload space for anything.

The base directories (here "original" and "new") are configurable in a config file and relative to the workspace directory of the GMM.

#### Import

The admin can select multiple original assets for import. The GMM will then automatically create asset tasks from them, check for conflicts with existing assets and, if no conflicst occur, add them. If 

Changes in either of the directories (e.g. changing an existing asset path) are not synced with each other, so moving around existing folders is probably a bad idea. If an asset path is changed coherently in both directories, the corresponding task should be deleted before and re-imported after the directory change.

For this to work, deleting a task must not delete any of the corresponding new asset files. Instead, on import of an original asset, the user will be asked how to deal with already existing new asset folders.

## Notes
#### Previews
* The original asset previews must be created on task creation (asset import).
* The new asset previews must be created whenever a new asset is being uploaded or deleted.
* Both previews may not be existent (original not available if it is a completely new asset).

#### Dependencies
* Since every asset is identified only by its name ingame, not by its path, multiple assets with the same name cannot be allowed.
* A 3D model does not specify wether it depends on an original or a new texture. Original 3D models always depend on original textures, whereas new 3D models prefer to depend on new textures, but may depend on an original texture if a new one ist not available.

#### Ideas
 * Enforce that an easily readable, expressive name must be thought of and assigned to each asset. The original asset names are extremly abbreviated and thus annoying to work with.
 * A lot of textures are just a blend of multiple other textures. This could be represented as special typ of dependency between texture tasksm which would made it easier to update blend textures on texture changes.
 * Integrate previews into hompage old-vs.-new slider gallery or into a homepage 3D gallery.

---
Concrete features and issues: https://github.com/Katharsas/GMM/milestones/Files%20and%20Assets