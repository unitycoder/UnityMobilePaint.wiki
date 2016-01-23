Easy way to get started is to use one of the example scenes (such as scene_MobilePaint_NewUI_Default.scene) and adjust settings from there, but if you prefer starting from scratch, here are some notes.

## Setting up MobilePaint Scene ##

### Required Objects in the Scene ###
- Main Camera (usually in Orthographic mode)
- DrawingPlaneCanvas (empty gameobject with MeshFilter,MeshRenderer and MobilePaint.cs script)
- For DrawingPlaneCanvas MeshRenderer material start with "CanvasDefault.mat" or other included example materials
- @PaintManager (empty gameobject, with PaintManager.cs script, assign DrawingPlaneCanvas gameobject into MobilePaintReference field)
- Canvas (default UI Canvas, doesnt have to have anything inside it)
- EventSystem (default UI eventsystem, its automatically added when you add UI Canvas)
- Note: MeshCollider component is added to DrawingPlaneCanvas at CreateFullScreenQuad() so that raycasting works

Hit play to test scene, you should be able to draw with default brush and color.


### Optional Gameobjects & Components ###
- DrawingPlaneCanvas requires Linerenderer component, only if line tool is used (with LinerendererPreviewLine.mat)
- linePreviewCircle.prefab should be added to scene and added to MobilePaint "PreviewLineCircle" field as reference, if line tool is used (this prefab is used to draw line preview start and end circles)
- UI buttons (for changing colors, modes, etc.. see example scenes how they are linked together)
