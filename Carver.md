![carver_tool_icons](https://github.com/user-attachments/assets/6c7099d6-61d7-43ef-b2f4-c9a3b7827298)

# Introduction
Carver tools are a set of tools for quick and easy cutting of mesh. They were originally written for "Carver" add-on, which was bundled with Blender til 4.2 (and is still available on the official extensions platform, although not maintained), but these tools are adapted, enhanced, modernized, and fitted to Blenders UI/UX. Many of the Carver tools features are not from the original add-on, and more will be added in the future as well.

There are currently three Carver tools: `Box`, `Circle`, and `Polyline`. While each has its quirks and features not available to others, in essence, they all work the same: They allow users to draw 2D, primitive shapes in the viewport, which are then extruded and used as boolean cutters on active, or selected objects _(currently, cutter shapes can only be drawn in screen space, but it is one of the goals to support surface-aligned drawings)_.

The design of Carver tools aims to mimic Blenders various built-in gesture and mesh creation tools, so users can intuitively interact with them without having to adapt to new UX. They're also integrated with the rest of the "Bool Tool" system: Existing operators for toggling, removing, and applying operators work alongside Carver tools; they're influenced by same user preferences; cutters created by Carver tools are listed in Booleans panel, and etc.

---
### Workflow

Carver tools work on meshes in object and edit modes. With one of the tools selected user can click-drag `LMB` to start creating the shape (which will be created on release), or, alternatively, click and finalize the shape with a second click. In addition, holding `Ctrl` will start the operator with inverted snapping mode, holding `Shift` will start creating a perfect square/circle, and holding `Alt` will start creating shape from the center origin point. Operators can also be accessed in menus or called from `F3` search for one time use.

The workflow is different for the `Polyline` tool, which can only start by clicking (and doesn't support `Shift` and `Alt` modifier keys), after which every click of the mouse is registered as a new point, which will later be converted into mesh vertices. To finalize the shape after drawing all the points and execute the operator user has to press `Enter` (which also works for other tools).

<br>

Tools, just like rest of the "Bool Tool" support two workflows:
- **Destructive**
<br>In destructive workflow boolean modifiers are applied on objects upon their creation, and don't leave a mark (similar to auto-boolean operators). While it's easy to understand and work with, destructive boolean workflow has some important caveats. Applying modifiers and creating n-gons can drastically affect meshes and their results heavily depend on modifier stack and apply order, both of which can be controlled by tool settings and add-on preferences.
- **Modifier**
<br>In non-destructive, modifier workflow boolean modifiers are kept unapplied, and cutters kept in separate "boolean_cutters" collection. This allows users to adjust cutters position, shape, normals, and etc. any time and decide when to apply modifiers and finalize results (note that having many boolean modifiers, especially on dense meshes can have performance costs). Cutters for active object are listed in the sidebar panel and can be toggled, removed, or applied from there (the recommended way). Utility operators in `Shift-Ctrl-B` menu can also perform those operations for all cutters at once.

Boolean solver can also be chosen in tool properties (and doesn't follow add-on preference with the same name, because when working with workspace tools solver can be different for each cut). Note that changing solver will only change solver for future cuts. For existing modifiers you will have to change property directly in the modifier.

Regular "Bool Tool" utility operators for toggling, removing, and applying cutters work on cutters created by Carver tools too, but there can be some differences to better fit the workspace tool workflow. Carving cutters are considered special, and otherwise useless, and when removed they're completely removed from the scene instead of being restored as regular objects.

---
### Selection
Carver tool has complex and interesting selection logic which can support multiple different workflows:
- By default, tools work only on selected objects (and cutters are parented to active). Even if unselected objects are overlapping with the shape they won't get cut.
- If there are no selected objects tool will cut every object that will overlap with its shape's (red overlay) bounding box, and select them afterwards, so that next cut will only be added to them.
- If user has multiple objects selected only those which overlap with the shape's bounding box will get boolean modifiers. That means user doesn't have to worry about selecting the correct objects: you cut what you see! That saves performance too, because objects that wouldn't get affected by the cutter anyway don't have unnecessary modifiers added.
- For `Polyline` tool, the bounding box of the shape isn't visible, so for unconventional shapes, it is possible that some of the objects that don't directly overlap with the shape, but are in proximity will receive modifiers (more precise calculations to avoid this would harm the performance, so isn't pursued).
- If you have objects selected, but draw a shape that doesn't overlap with any of them operator will fail silently and none of the objects will receive a modifier.
- If the shape is arrayed and there are selected objects, every object that overlaps with either of the duplicates will get cut too. If there is nothing selected all the objects that overlap with duplicates will be selected and receive a modifier.


---
### Alignment / Orientation

_Currently, cutters can only be drawn in screen space and can not be aligned to mesh surfaces, but the latter is one of the future goals of the add-on (contributions welcomed!). Many of the default settings are chosen because they best fit view-aligned drawings, and can be changed in the future._


---
### Depth

The second tool property is Depth, which controls how deep the cut will be, or in other words how much the cutter plane will be extruded.
- **View** depth, in simplest terms, means that the object will be cut all the way through. It is the simplest one, and the best fit for concepting work, when the overall shape and silhouette are being carved.
- **Cursor** depth means that the cutter will be extruded to the 3D cursors location. This allows users to manually define how deep the cut will be by placing a 3D cursor (for example, in the default scene cube will be cut through the middle point, because the 3D point is placed in the middle of the default cube).