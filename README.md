# JibJab Blender Rigs
The stars of the JibJab Electoral Universe have now ascended to the third dimension over 20 years after their Macromedia Flash debut!

*To download these files, hit Code > Download ZIP.*

[<img src="https://www.cablehare.com/assets/images/misc/jibjab-blender-rigs-tech-demo-thumbnail.png" alt="Watch the Tech Demo" width="640px">](https://www.youtube.com/watch?v=Jt_b8pRpbVQ)

*PLEASE NOTE: These files are NOT public domain! They are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); see [Licensing](#licensing) for more details.* 

## Characters
- George W. Bush
- Dick Cheney
- John Kerry
- John Edwards
- Howard Dean
- Bill Clinton
- Faceless (for custom rigs; see [Custom Rigs](#custom-rigs))

## Features
- Fully rigged armature
- Hand control via drivers
- IK mechanisms for arms and legs
- Scream toggle in Dean's jaw bone
- Side Head toggle in Kerry and Clinton's jaw bone
- An assortment of accessories (including Kerry's three Purple Hearts, which we couldn't do without)

## Importing Accessories
To import accessories (e.g. the Purple Heart medal), import your desired accessory as a Mesh Plane (Image > Mesh Plane). Then, in the Material tab, set Roughness and IOR to 1.0.

## Custom Rigs
To make a custom rig with a custom face (either from the JibJab .swfs or your own image):
- Get the images for the face and the jaw in a .png format
    - Use [FFDec](https://github.com/jindrapetrik/jpexs-decompiler) to decompile JibJab .swfs
- Upload the face and jaw images to Blender
- In the Material tab, set Roughness and IOR of both images to 1.0
- Delete the old head and jaw image from the rig you're modifying (or use a copy of the Faceless rig)
- Parent the face image to the armature's Head bone and the jaw image to the armature's Jaw bone.
- **IMPORTANT:** In the hands objects, you must create single-user copies of the hand materials! Then, for each hand material, go to the Shading editor, create a single-user copy of the hand image sequence, and edit the Offset driver so that they reference your custom rig's armature.

Sorry in advance for how convoluted it is to make a new rig 😭

## Things to Note
- Use Blender 5.2.5 or later to open these files.
- You need to know how to use Blender to use these rigs. I don't have time to offer instructions or tutorials beyond what I've written in this README file.
    - If you're completely new to Blender, check out [this tutorial by RoBuilder](https://www.youtube.com/watch?v=peSv5IT5Ve4) to get you started.
- Neither I (CableHare) nor JibJab Media Inc. endorse whatever gets made with these files.
- If you encounter any bugs or issues, please don't hesitate to [email me!](https://cablehare.com/contact)

## Licensing
These rigs are licensed under the [CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- You must credit me (preferably by linking to [cablehare.com](https://cablehare.com)) and the Spiridellis Brothers (preferably by linking to [spiribros.com](https://www.spiribros.com/)) if you use these files.
- You may not profit off of these files.
- If you redistribute these files, you must do so under the same CC BY-NC-SA 4.0 license.

![CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)

## Legal
These rigs have been released with permission from JibJab cofounder Gregg Spiridellis.
Check out his website: [spiribros.com](https://www.spiribros.com/)