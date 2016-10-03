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
			
Applies a scale (centered on the origin) to all elements of the model.  Smaller numbers lead to smaller imported models.  This scale will be saved in properties/object/MMD Model information and automatically reversed on any export.  Default value is 0.2.

			iii. Clean Model
			
When checked, mmd_tools will attempt to repair invalid faces and vertices upon import.  It is nevertheless recommended that you validate and, if necessary, repair any model prior to importing into Blender.

			iv. Rename Bones
			
This will rename bones using the standard MMD organization of right/left into a system that Blender can recognize, permitting appropriate mirroring.  (The export script will automatically convert these names back into the MMD standard.)

			v. Use MIP maps for UV textures
			
When checked, mmd_tools will generate mip-maps for the model's main texture.  The method for generating mip-maps may lead to artifacts, and so you you may disable this on import as desired.

			vi. Influence of .sph and .spa textures
			
These will reduce the influence of attached sphere textures, lightening mult spheres and darkening add spheres as the influence is reduced.  This is the same as reducing the diffuse color under the influence subsection of the specific texture in the properties view.

			vii. Log level and create log file
			
Specifies the verbosity of feedback from importing.  If enabled, the log file will be written to the same directory as the model being imported, in the format [model file name].mmd_tools.import.log .

		i. Export Model
		
			i. Copy Textures
			
If enabled, any texture images referenced by the model will be written to the appropriate directory, relative to the exported model.  Existing files will be overwritten.

			ii. Sort Materials
	
When editing an imported model, existing materials may end up in a different order than the original model, affecting transparency and draw order.  Enabling Sort Materials tells mmd_tools to attempt to restore the original material order.

			iii. Sort Vertices
			
By default, mmd_tools does not pay attention to vertex order, and may export vertices in any order that it deems fit.  This may affect some effects used via MME.  To write vertices in the original order from an imported file, enable Custom.  To write vertices in an order sorted by Blender, enable Blender.

			iv. Log Level
			
As with importing a model.  If enabled, a log file will be written to the destination directory.

		j. Import Motion
		
		h. Export Motion

	2. Display Items
	
Display Items allows you to edit the display panel necessary for MMD's handling of animation.  The top panel allows the selection or creation of display groups that may be selected, edited, reordered, deleted, or created.  The bottom panel shows the elements of that group, which may be similarly selected or edited.  Note that selecting, for instance, a bone and changing its type to Morph will lead to problems with MMD.

When a bone entry has been selected, its corresponding bone can be rapidly selected from the Display Items subsection through the Select button.

	3. Morph Tools
	
Morph Tools allows you to edit the MMD specific paramters of morphs.  Blender respects only vertex morphs, in the form of shape keys (see below).  However, morph parameters should be preserved through import-export cycles, and can be edited from this panel.

	4. Rigid Bodies
	
This subsection provides a list of rigid bodies contained in the selected model.  They can be rapidly selected from this panel.

	5. Joints
	
This subsection provides a list of joints contained in the selected model.  They can be rapidly selected from this panel.

C. mmd_utils

	1. Material Sorter
	
For situations where it is important (generally having to do with transparency), Material Sorter allows specification of material order.  It will allow sorting of any materials contained within a single object, and so is no longer of use once a model has been separated by materials.

	2. Meshes Sorter
	
Meshes Sorter allows rapid selection of any of the sub-objects of an MMD model, for use after it has been separated by materials.

D. Materials

	1. MMD Material
	
Using the information in the MMD Material subsection of the Material tab of the Properties panel, you may alter any of the material parameters used by MMD.  Note that while changing any of these will affect both the Blender render and any exported model, changing Blender specific alternatives will affect only the Blender render, but not any exported model.  For example, changing the Specular Color subsection of MMD Material will change Blender's Specular (in the Specular subsection of the same panel), but changing Blender's Specular will not change the Specular Color in MMD Material.
Edge line is not implemented in Blender rendering by mmd_tools.

	2. MMD Texture
	
The MMD Texture subsection of Materials allows specification of the fields and flags used for texturing MMD models.  As with MMD Material settings above, mmd_tools will propagate changes made in this subsection to other elements of Blender, but not vice versa.  That is to say, changing the sphere blend mode in MMD Texture will affect Blender's render, but changing Blender's render by changing the blend mode in Texture/influence will not affect MMD Texture settings, nor any exported models.

E. Object

	1. MMD Model Information
	
This allows one to edit the various model-specific fields used by MMD models.  Change MMD IK Loop Factor is no longer used.

F. Modifiers and Vertex Groups

	1. mmd_bone_order_override
	
Due to the different ways that Blender and MMD handle bones, bone order is of little importance to Blender, but of potentially great importance to MMD.  In order to preserve bone order through import/export cycles, imported models are generated with the mmd_bone_order_override modifier.  So long as this modifier exists, unapplied, to even a single object contained in the model, mmd_tools will use this on export to restore bone order, to the extent allowed by edits made in Blender.

If bone order is unimportant for your model, you may safely delete or apply this modifier.

	2. mmd_edge_scale
	
mmd_tools keeps track of the edge scale vertex attribute used by MMD models through the mmd_edge_scale vertex group.  If a vertex is deleted from this group-- or the entire group itself is deleted-- mmd_tools will provide the default edge scale of 1 on export.  If your model does not take advantage of per-vertex edge scale, you may safely delete this vertex group.  If you do not delete this vertex group, be aware of how it may affect weight normalization and limited vertex groups.

	3. mmd_vertex_order
	
mmd_tools keeps track of imported vertex order via the mmd_vertex_order vertex group.  As with mmd_edge_scale above, this vertex group is safe to delete if you do are not concerned with vertex order, and as above, be aware of its effects on editing weights within Blender.
 
G. Shape keys and morphs

MMD's vertex morphs are represented by Blender's shape keys.  New shape keys that are created within Blender will be exported as morphs.  These morphs will be exported to morph group 4 (lower right) by default.  Newly created shapekeys will not be available as morphs to functions like Display Items (above) until they have been exported to a MMD format and then re-imported.

All models require a "Basis" shapekey to properly export into MMD-friendly formats.  If your mesh does not possess a "Basis", one can easily be created from the Shape Keys subsection of the Data tab of the properties panel, with a mesh selected.  Hit the + button to create a new shape key; if none yet exist, this will be created as the Basis key.  (This is most frequently necessary when shape keys have been deleted in order to apply modifiers.)

H. Outliner

Understanding the hierarchy with which mmd_tools imports models can be important.  Models with an improper hierarchy may not export properly.

Each model consists of a single base parent object which contains model_arm, joints, rigidbodies, and sometimes temporary children.  Joints and rigidbodies contain children holding MMD relevant (unbuilt) data for each.  When rigid bodies are built (above), the main parent and the temporary child are populated with Blender-friendly objects that enable physics.  By default, joints and rigidbodies groups are not displayed in the preview; these objects can be viewed by clicking the eye (preview) icon to the right of each on the Outliner panel.

<Modelname>_arm contains mesh, bone, modifier, and vertex group data.  By default, <modelname>_arm is hidden, while its child <modelname>_mesh is displayed in the preview.  Bones can be viewed by unhiding <modelname>_arm, and are contained in a nested hierarchy within the Pose child of <modelname>_arm.  <Modelname>_mesh is another child of ><modelname>_arm which contains object modifiers, vertex groups, and all meshes, organized by material.  These meshes are in the <modelname> child of <modelname>_mesh.  Each mesh (material) also has texture image data as a child.

I. Known Issues and Common Problems

	1. SDEF
	
mmd_tools does not respect SDEF deformation methods.  Any SDEF vertices will be converted to BDEF2 deformation upon import.  This will persist through export.  If you need SDEF deformation, it's recommended that you separate SDEF vertices into new materials to more easily restore SDEF deformation following export.  If you need alternate centers for SDEF deformation, you may want to place markers of some sort on these centers to more easily shift bones and place these centers.

	2. Texture Export
	
Some objects that can be generated or imported into Blender have integrated images.  These images will not always be exported in an MMD-friendly file format.  This can cause display errors in MMD or other editing applications.  If you are encountering errors after generating a new MMD model with texture export, please verify that these textures are in MMD compatible file formats and convert them as necessary, or delete the textures from the impacted materials.

	3. Bones and Posing
	
Blender and MMD sometimes handle bones in very different manners.  While most basic bone structures are handled properly (i.e., identically to MMD) in Blender with mmd_tools, some more complicated structures may not be.

mmd_tools defaults to a posed model.  When IK bones are not placed in default locations identical to their IK targets, this can mean that models become deformed when there was no intention to deform them.  In order to prevent this issue and guarantee that your mesh isn't suffering any unexpected deformation, you may want to place your model in rest position.  The easiest way to do this is to select your armature from the outliner by clicking on <modelname>_arm, then switch to the data tab of the properties panel.  Under the Skeleton subsection, click the "Rest Position" button to prevent any accidental pose.

	4. Custom Normals
	
MMD models can contain custom normal data for each vertex.  mmd_tools handles this via Blender's Custom Split Normals Data.  Unfortunately, Blender's handling of this data can easily lead to difficult-to-diagnose artifacts when vertices are merged, leading to Blender adopting one or the other custom normal rather than averaging them.  Prior to merging vertices, it's advised that you clear custom split normal data.  You can do this by selecting one or more vertices then, on the Geometry Data subsection of the data tab of the properties panel, clicking the Clear Custom Split Normals Data.

	5. Precision and Mirroring
	
Blender and MMD do not use the same precision for their data.  This can lead to slight shifts in position.  Normally, these shifts are far too slight to be meaningful.  However, they can very easily be enough to break mirroring.

	6. Export as previewed
	
In general, mmd_tools will attempt to export a model as it is displayed in the preview.  Shapekeys and modifiers that are previewed, but not necessarily applied, may all affect an exported mesh.  However, in some situations, unapplied modifiers may not export properly.  If you find this to be the case, you may need to apply the modifier.  Unfortunately, this will require deleting all shape keys from the relevant object, and then recreating a Basis shapekey after the modifier application to enable export.

	7. Texture Seams
	
mmd_tools exports materials with UV seams by duplicating vertices that lay along those seams.  If autosmooth is enabled, Blender can easily create inappropriate normals for these vertices.  If you are having this problem, you may wish to disable autosmooth, or by merging these vertices any time Blender separates them, and letting mmd_tools handle their separation at time of import, when it will preserve their (merged) normals).  Alternatively, these normals can be fixed relatively easily in an application like PMXE through the Join Near Normals operation.

	8. Weight Painting and Vertex Groups
	
One of the major advantages of editing MMD models in Blender is the ease with which BDEF4 weights can be created and edited.  However, there are a number of pitfalls to be wary of.

It is easy to create a vertex in Blender that is weighted from more than four bones, but MMD is limited to BDEF4.  When mmd_tools encounters a vertex weighted to more than four bones, it drops the least influential, then renormalizes, but this renormalization may lead to issues.  Before exporting, it's recommended that you use the "Limit Total" tool from the Weight Tools subsection of the Tools tab of the Weight Painting toolbar, limiting yourself to 6 vertex groups.  Keep in mind the additional vertex groups of mmd_edge_scale and mmd_vertex_order.  The default locking of these groups will not prevent them from counting toward the limited total.  If you have deleted one or both of these vertex groups, adjust your limit appropriately.

It's additionally easy to create weights that are not normalized in Blender.  Although mmd_tools should now renormalize these weights properly, provided that vertex groups are appropriately limited, you may wish to normalize them manually.  Unfortunately, the default locking of mmd_edge_scale and mmd_vertex_order will not prevent them from factoring into the Normalize All tool (accessed from Weight Tools subsection of the Tools tab in Weight Painting mode) in Blender 2.77.  If you need to normalize weights in Blender, you will need to delete these two vertex groups.