

This article explains how to import Yakuza animations to Blender.

***

## Before importing
Before importing GMTs, you should make sure you have a compatible armature in the scene. The armature should have the same bone names and hierarchy as the GMT animation you're importing.

For that, you should use the [Yakuza GMD Blender addon](https://github.com/theturboturnip/yk_gmd_io/releases) and import a GMD model. The model you import should be from the same game as the GMT you want to import. Otherwise, there might be some issues with bone names/hierarchy that might break the animation.

**When importing a GMD, you should NOT enable the "Load Animation Skeleton" option**. That option was only needed for the old GMT importer addon. This addon does not need that option enabled.

Don't worry, if you want to use a GMT with another kind of armature, you can [[retarget the animation to another armature | retargeting-yakuza-animations]], after importing the animation using the Yakuza GMD armature.

***

## Importing a GMT file
The import dialog can be found in the File menu in Blender: `File -> Import -> Yakuza Animation (.gmt/.cmt/.ifa)`

After opening the dialog, browse for the GMT file you want to import and select it. Next, you should check the Import Options on the right side of the dialog, and change them according to the GMT you're importing:

<img width="292" height="175" alt="image" src="https://github.com/user-attachments/assets/4f228d69-56cf-4db1-b85a-0cdeecbe7cec" />

**The addon will automatically detect the GMT version for you, so you don't need to select which game it is from.**

Here's a brief explanation on the options:

- **Target Armature**: The armature (existing in the scene) that the animation will be imported to. This is automatically chosen based on the armature that is currently selected in the scene, but it can be changed here. This affects how the animation works, so it's important that you use the correct armature (i.e. Yakuza 0 Kiryu armature for Yakuza 0/Kiwami Baka Mitai animation).

- **Merge Vector**: This option merges the animation from `vector_c_n` bone to `center_c_n` to make it much simpler to modify the animation. You should keep it enabled at all times. Only disable it if you want to see the raw animation and *not* modify it at all.

- **Use Scale**: This option scales the armature based on the character height (in cm) provided for accurate preview of the animation. Mostly applies to OOE and OE games.

- **Import as Path Animation**: Some animations don't have any bone names in them and just animate the root bone. This can be used to import such animations. Mostly used in asset animations in HActs.

- **Is Auth/Hact**: If the GMT you're importing comes from the `auth` or `hact` folders/pars in the game, then you should enable this option. Otherwise (if the GMT is from `motion` folder or somewhere else), keep it disabled. It affects how `vector_c_n` is merged, and is required to be correct according to the origin of the GMT in order to properly import the animation.

You can check the [[Addon Options]] article for alternate descriptions of these options.

After changing the options, click the `Import Yakuza GMT` button at the bottom of the window, and the animation will be imported.

Note that, after importing the GMT, the current scene frame will be reset to the beginning of the animation, and the frame range will be set to that of the GMT. This way, you can play the animation and it will loop again once it is over.

### After importing, if the animation doesn't have hands animated, then it might be using [[hand patterns | Modifying-Animation-Patterns]]

***

## Importing a CMT file
This addon can also import CMT files, with some limitations. CMT is the format for camera animation. In order to import a CMT file, all you have to do is open the import dialog (same step as with GMTs) and select a CMT file. The import options do not matter at all for CMTs.

Keep in mind that if supported, Depth of Field (DOF) will be enabled for CMTs. Only Kenzan CMTs do not support it, although Old Engine games might *not* be using DOF in the game. Therefore, if you switch to Render mode in Blender and the DOF does not look correct, you should disable it. For Dragon Engine games, the DOF looks similar to in-game, so you should keep it enabled.

After importing, the animation will applied on the camera in the scene. You should make sure a camera object exists in the scene before importing CMTs.

***

## Importing an IFA file
IFA files contain facial poses for Yakuza 3-5. They can be imported as well. The importing process is similar to importing GMTs, but you only need to care about the **Target Armature** in the importer options. Other options are irrelevant.

## Importing Face Target GMT
OE and DE GMTs support animating the face through face targets. This allows face animation to look proper on all sorts of characters' faces compared to animating the bones directly which would make it look bad on other faces. This technique is commonly used on OE and DE HActs.

Instructions for OE (untested in DE but the process should be the same other than finding the face target gmt)
1) Import the character model through GMD plugin in **Animation mode** (**Import > Yakuza Skinned GMD for animation**) (else, the face might look wrong!)
2) Merge all meshes into one by selecting them all and pressing CTRL+J (so that it looks accurate) if you don't do this it will try to import it into any mesh that has **face** in its name and it may look a bit inaccurate
3) Import the face.gmt and then the face target GMT through **Import > Yakuza Face Target Animation** (example: f_kiryu_res.gmt in the mesh directory or the generic ones in chara_common/face_target_common)
4) The mesh should now have shape keys. Select the mesh and go to **Data > Shape Keys** to confirm.
5) Import your GMT onto the character. Their face should be animated through the shape keys if the GMT is using Face Target to animate the face.

You only have to do steps 1-4 once.