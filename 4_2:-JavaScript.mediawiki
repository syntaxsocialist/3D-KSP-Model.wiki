{|
!Object Type
!Object Title
!Script Actions
!Notes
|-
|List
|goToObject
|On Update: Sets value of boolean object "viewUpdate" to true
|* Script ensures that zoom and centre actions will be executed when active body changes
|-
|Number
|UT
|On Update: Sets active pane to 3D Graphics and centres it on the point "cameraCentre"
|
|-
|Number
|zoomExp
|On Update: If "viewUpdate" is true, then 3D Graphics pane zooms in by amount described by "zoomExp" and resets "viewUpdate" to false
|Only executes when triggered by update of "goToObject"; otherwise it would zoom the 3D view on any update of "cameraCentre" (caused by update of "UT" or itself).
|-
|Point
|cameraCentre
|On Update: Sets active pane to 3D Graphics and centres view on "cameraCentre." Also, if "viewUpdate" is "true", orients view to "viewVector" and zooms view by "zoomExp"
|* Known issue: viewVector script action is not working and has been commented out.
* Script keeps view centred on active body without restricting zoom actions by user.
|-
|Boolean
|chNameTags
|On Update: parses list "bodyLocations" to set labels for celestial bodies to visible or hidden
|
|-
|Boolean
|chNodeTags
|On Update: parses list "nodePts" to set labels for Pe/Ap and AN/AN to visible or hidden
|
|-
|Button
|btnPlay
|On Click: begins animation of "UT", sets "btnPlay" to hidden, sets "btnPause" to visible.
|"btnPlay" and "btnPause" are two separate objects, laid one on top of another, to create the illusion of a single button that changes its appearance when clicked.
|-
|Button
|btnPause
|On Click: stops animation of "UT", sets "btnPlay" to visible, sets "btnPause" to hidden.
|"btnPlay" and "btnPause" are two separate objects, laid one on top of another, to create the illusion of a single button that changes its appearance when clicked.
|-
|Button
|btnZoomIn
|On Click: sets active pane to 3D Graphics, zooms view by amount described by "zoomFactor" slider
|0.01 added to "zoomFactor" value to avoid dead button when "zoomFactor" is set to 1
|-
|Button
|btnZoomOut
|On Click: On Click: sets active pane to 3D Graphics, zooms view by amount described by "zoomFactor" slider
|0.01 added to "zoomFactor" value to avoid dead button when "zoomFactor" is set to 1
|}