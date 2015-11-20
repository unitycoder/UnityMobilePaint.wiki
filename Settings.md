# MobilePaint

### Enable Touch
* Is touch mode enabled? If not, then mouse mode is used
* Default value: false (some mobile only scenes might have it on)

### Paint Layer Mask
* In which layer the DrawingPlaneCanvas is. Used for raycasting layermask.
* Default value: Default

### Create Canvas Mesh
* If enabled: create full screen quad, else use existing mesh (on this same gameobject)
* Default value: true

### Reference Area
* You can assign UI element here (like Panel). Canvas size/position/margins are then taken from that object.
* Default value: null

### Connect Brush Strokes
* When drawing & moving fast, should we connect previous position to current position with line
* Default value: true

(MORE TODO)