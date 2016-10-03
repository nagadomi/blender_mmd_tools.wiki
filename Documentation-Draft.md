Work in progress.

I. mmd_tools

MMD Tools is a blender addon for importing and exporting model or motion data related to MikuMikuDance.  As it is under ongoing development as of writing (2 October 2016), it is recommended that you download the dev_branch of mmd_tools, available at https://github.com/powroupi/blender_mmd_tools/archive/dev_test.zip .

A. Installation

To instal MMD Tools to Blender 2.78, copy the mmd_tools folder to Blender\2.78\scripts\addons, then enable MMD Tools in Blender from the Add-ons tab of User Preferences dialog.
Upon installation, two new tabs will become available from the tool panel: mmd_tools and mmd_utils, MMD Material and MMD Texture  subsections will open for the Materials section of the Properties tab, and a MMD Model Information subsection will open for the Object section of the Properties tab.

B. mmd_tools

1. Operator

a. Create Model

This creates the heirarchy structure necessary to the successful export of an MMD model, as well as the single bone MMD requires.  It does not create any meshes.  To attach meshes to this structure, use Attach Meshes to Model below.

b. Convert Materials for Cycles

c. Separate By Materials

Imported models are stored as a single object by default.  To rapidly separate each material in a model into a separate object, select the model, then Separate By Materials.

d. Join Meshes

Join Meshes is the reverse of Separate By Materials.  To rejoin all objects making up an imported model, select any object belonging to that model, then Join Meshes.

e. Attach Meshes to Model

This will locate any meshes not part of an imported model and attach them to the last material in the selected imported model.  To use this, select any part of any imported model and Attach Meshes to Model.  There's no need to select any of the new meshes you wish to attach.  Meshes already part of an MMD model will not be affected (for instance, if you have imported two separate models into a single Blender scene.)

If you are attaching to an MMD model that contains meshes, you may alternately select a material and the mesh you wish to attach, then join those objects (ctrl J).

f. Apply and Clean Bone Constraints

MMD and Blender handle bone appends in different fashions, requiring some translation.  To translate between these, use Apply to translate appends into a form usable by Blender, or Clean to translate appends into a form usable by MMD.

g. Build and Clean Rigid Body

Just as with bones, physics are handled differently by MMD and Blender.  Use Build to translate rigid body information into a form usable by Blender, and Clean to translate rigid body information into a form usable by MMD.

h. Import Model

i. Mesh/Armature/Physics/Display/Morphs

By disabling any of these buttons you can limit which elements of a model are imported into Blender.  By default, all elements are imported.

ii. Scale

Applies a scale (centered on the origin) to all elements of the model.  Smaller numbers lead to smaller imported models.  Default value is 0.2.

iii. Clean Model

When checked, mmd_tools will attempt to repair invalid faces and vertices upon import.  It is nevertheless recommended that you validate and, if necessary, repair any model prior to importing into Blender.

iv. Rename Bones

This will rename bones using the standard MMD organization of right/left into a system that Blender can recognize, permitting appropriate mirroring.  (The export script will automatically convert these names back into the MMD standard.)

v. Use MIP maps for UV textures

When checked, mmd_tools will generate mip-maps for the model's main texture.  The method for generating mip-maps may lead to artifacts, and so you you may disable this on import as desired.

vi. Influence of .sph and .spa textures

These will reduce the influence of attached sphere textures, lightening mult spheres and darkening add spheres.  This is the same as reducing the diffuse color under the influence subsection of the specific texture in the properties view.

vii. Log level and create log file

Specifies the verbosity of feedback from importing.  If enabled, the log file will be written to the same directory as the model being imported, in the format [model file name].mmd_tools.import.log .

i. Export Model

j. Import Motion

h. Export Motion

2. Display Items

3. Morph Tools

4. Rigid Bodies

5. Joints

C. mmd_utils

1. Material Sorter

2. Meshes Sorter

D. Materials

1. MMD Material

2. MMD Texture

E. Object

1. MMD Model Information

F. Modifiers and Vertex Groups

1. mmd_bone_order_override

2. mmd_edge_scale

3. mmd_vertex_order
 
G. Shape keys and morphs

H. Hierarchy

I. Known Issues and Common Problems

	1. SDEF

	2. Texture Export

	3. Bones

	4. Custom Normals
