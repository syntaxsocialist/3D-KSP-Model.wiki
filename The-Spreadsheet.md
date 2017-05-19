{| class="wikitable mw-collapsible"
!Row #
!Row Title
!Explanation
!Input
!Additional Notes
|-
|1
|<Body Name>
| -
| -
| -
|-
|2
|'''ORBITAL/PHYSICAL PARAMETERS'''
| '''-'''
| '''-'''
| '''-'''
|-
|3
|SMA (Mm)
|Semi Major Axis
|direct
|
|-
|4
|SmA (Mm)
|Semi minor Axis
| =<row3> sqrt(1 - <row8><sup>2</sup>)
|[More about this calculation](https://en.wikipedia.org/wiki/Semi-major_and_semi-minor_axes)
|-
|5
|Pe Radius (Mm)
|Distance from centre of Sun to Pe
|direct
|
|-
|6
|Ap Radius (Mm)
|Distance from centre of Sun to Ap
|direct
|
|-
|7
|Foci Distance (Mm)
|Distance between foci of ellipse representing orbit
|=<row6> - <row5>
|
|-
|8
|Eccentricity
|Eccentricity of orbit (between 0 and 1)
|direct
|
|-
|9
|Inclination
|Inclination of orbit, converted from degrees to radians
|=<degreeValue> π/180
|Degree value input directly, then converted to radians.
|-
|10
|Longitude of AN
|Angle btwn reference direction (λ) and ascending node of orbit
|=<degreeValue> π/180
|Measured on '''reference plane''' [see diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Orbit1.svg/555px-Orbit1.svg.png). Degree value input directly, then converted to radians.
|-
|11
|Argument of Pe
|Angle between AN and Pe
|=<degreeValue> π/180
|Measured on '''body's orbital plane''' [see diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/e/eb/Orbit1.svg/555px-Orbit1.svg.png). Degree value input directly, then converted to radians.
|-
|12
|Period (s)
|Orbital period in seconds
|direct
|
|-
|13
|Mean Motion (rad/s)
|Radians per second that the body moves on its orbit
|=2π/<row12>
|[More about this calculation](https://en.wikipedia.org/wiki/Mean_motion)
|-
|14
|M.Anom at UT=0
|Mean anomaly of body at game start
|direct
|
|-
|15
|Equatorial Radius (Mm)
|Radius of body
|direct
|
|-
|16
|Atmo Alt. (Mm)
|Height of atmosphere, where applicable
|direct
|
|-
|17
|SOI Radius (Mm)
|Radius of body's sphere of influence
|direct
|
|-
|18
|'''CONICS'''
|'''-'''
|'''-'''
|'''-'''
|-
|19
|Normal Vector (Parent Bodies)
|For bodies with moons: vector parallel with z-axis, originating at parent body
|=Ray[<row36>, (x(<row36>), y(<row36>), z(<row36>) + 1)]
* where ['''x(), y(), and z()'''](https://wiki.geogebra.org/en/Predefined_Functions_and_Operators) respectively return the x-, y-, and z-component of a point
* and ['''<nowiki>Ray[ <Start Point>, <Point> ]</nowiki>'''](https://en.wikipedia.org/wiki/Mean_motion) creates a ray starting at <Start Point>, travelling through <Point>.
|
|-
|20
|Orbit Axis
|Line perpendicular to body's orbital plane
|=Line[<parentCentre>, Vector[(1; <row10> - π/2; π/2 - <row9>)]]
* where ['''<nowiki>Vector[ <Start Point> ]</nowiki>'''](https://wiki.geogebra.org/en/Vector_Command) returns the position vector of the given point
* and ['''<nowiki>Line[ <Point>, <Direction Vector> ]</nowiki>'''](https://wiki.geogebra.org/en/Line_Command) creates a line through the given point with direction vector.
|For planets, <parentCentre> is '<nowiki/>'''origin'''<nowiki/>'. For moons, <parentCentre> is <row 36> of parent column.
|-
|21
|2nd Focus
|2nd focus of body's orbit
|=Rotate[Rotate[(<row7>; 0; 0), <row10>, <normalDir>], <row11> + π, <row20>]
* where ['''<nowiki>Rotate[ <Point>, <Angle>, <Axis of Rotation>]</nowiki>'''](https://wiki.geogebra.org/en/Rotate_Command) rotates the point by the angle around the axis of rotation.
|For planets, <normalDir> is '<nowiki/>'''xAxis'''<nowiki/>'. For moons, <normalDir> is <row19> of parent column.
|-
|22
|Reference Point (radius = SMA)
|Point on body's orbit where distance from centre of Sun is equal to SMA
|=Rotate[Rotate[(<row3>; 0; 0), <row10>, <normalDir>], <row11> - acos(-<row8>), <row20>]
* where ['''acos()'''](https://wiki.geogebra.org/en/Predefined_Functions_and_Operators) returns the arccosine (cos<sup>-1</sup>)
* and ['''<nowiki>Rotate[ <Point>, <Angle>, <Axis of Rotation>]</nowiki>'''](https://wiki.geogebra.org/en/Rotate_Command) rotates the point by the angle around the axis of rotation.
|For planets, <normalDir> is '**xAxis**'. For moons, <normalDir> is <row19> of parent column. There are two points on any elliptical orbit where radius=SMA. [More about this calculation here.](https://en.wikipedia.org/wiki/True_anomaly) Note that _r_ = _a_ = _a_ [(1 - _e<sup>2</sup>_) / (1 + _e_ cos _v_)] = cos<sup>-1</sup>(-_e_)
|-
|23
|Conic
|The ellipse representing the body's orbit
|=Ellipse[<parentCentre>, <row21>, <row22>]
* where ['''<nowiki>Ellipse[ <Focus1>, <Focus2>, <Point> ]</nowiki>'''](https://wiki.geogebra.org/en/Ellipse_Command) creates an ellipse with the two foci, passing through the point.
OR
=Circle[<parentCentre>, M22, M20]
* where ['''<nowiki>Circle[ <Point>, <Point>, <Direction> ]</nowiki>'''](https://wiki.geogebra.org/en/Circle_Command) creates a circle with centre at first <Point>, through second <Point>, and axis parallel to <Direction>.
|For planets, <parentCentre> is '**origin**'. For moons, <parentCentre> is <row 36> of parent column.
|-
|24
|Reference Plane (Parent Bodies)
|For bodies with moons: plane parallel to reference plane, passing through centre of parent body
|=Plane[<row36>, xOyPlane]
* where '''xOyPlane''' is the plane where z=0
* and ['''<nowiki>Plane[ <Point>, <Plane> ]</nowiki>'''](https://wiki.geogebra.org/en/Plane_Command) creates a plane through the given point, parallel to the given plane.
|Orbital inclination of children is relative to this plane (parent's equatorial plane), not to the parent's orbital plane; objects in KSP do not have axial tilt. [See this forum post.](http://forum.kerbalspaceprogram.com/index.php?/topic/94994-planar-inclination-confusion/&do=findComment&comment=1623680)
|-
|25
|'''POINTS & NODES'''
|'''-'''
|'''-'''
|'''-'''
|-
|26
|Pe
|Periapsis
|=Point[<row23>, 0]
* where ['''<nowiki>Point[ <Object>, <Parameter> ]</nowiki>'''](https://wiki.geogebra.org/en/Point_Command) returns a point on the object with given [path parameter](https://wiki.geogebra.org/en/PathParameter_Command).
|Path parameter is between 0 and 1. GeoGebra draws ellipses from their Pe, so '''Pe has parameter 0 or 1'''.
|-
|27
|Ap
|Apoapsis
|=Point[<row23>, 0.5]
* where ['''<nowiki>Point[ <Object>, <Parameter> ]</nowiki>'''](https://wiki.geogebra.org/en/Point_Command) returns a point on the object with given [path parameter](https://wiki.geogebra.org/en/PathParameter_Command).
|Path parameter is between 0 and 1. GeoGebra draws ellipses from their Pe, so '''Ap has parameter 0.5'''.
|-
|28
|AN
|Ascending Node
|=If[<row9> ≠ 0, Element[{Intersect[<refPlane>, <row23>]}, 1], Point[<row23>, <row10> / (2π)]]
* ['''<nowiki>Intersect[ <Object>, <Object> ]</nowiki>'''](https://wiki.geogebra.org/en/Intersect_Command) returns a list of the intersection points of two objects
* '''[<nowiki>Element[ <List>, <Position of Element n> ]</nowiki>](https://wiki.geogebra.org/en/Element_Command)''' yields the n<sup>th</sup> element of the list (1-index)
* '''[<nowiki>Point[ <Object>, <Parameter> ]</nowiki>](https://wiki.geogebra.org/en/Point_Command)''' returns a point on the object with given [https://wiki.geogebra.org/en/PathParameter_Command path parameter]
* and '''[<nowiki>If[ <Condition>, <Then>, <Else> ]</nowiki>](https://wiki.geogebra.org/en/If_Command)''' returns <Then> if condition evaluates to true, and <Else> if it evaluates to false.
|For planets, <refPlane> is '**xOyPlane**' (z=0). For moons, <refPlane> is <row24> of parent column.
|-
|29
|T.Anom of AN (for E.Anom)
|True anomaly of Ascending Node (measured with respect to Pe)
|=If[<row11> ≠ 0, Angle[<row26>, <parentCentre>, <row28>], 0]
* where '''[<nowiki>Angle[ <Point>, <Apex>, <Point> ]</nowiki>](https://wiki.geogebra.org/en/Angle_Command)''' returns the angle defined by the given points
* and '''[<nowiki>If[ <Condition>, <Then>, <Else> ]</nowiki>](https://wiki.geogebra.org/en/If_Command)''' returns <Then> if condition evaluates to true, and <Else> if it evaluates to false.
|Used to calculate eccentric anomaly of AN. [More about true anomaly calculation here.](https://en.wikipedia.org/wiki/True_anomaly) For planets, <parentCentre> is '**origin**'. For moons, <parentCentre> is <row 36> of parent column.
|-
|30
|E.Anom of AN (for M.Anom)
|Eccentric anomaly of Ascending Node (measured with respect to Pe)
|=If[<row29> > π, 2π - acos((<row8> + cos(<row29>)) / (1 + <row8> cos(<row29>))), acos((<row8> + cos(<row29>)) / (1 + <row8> cos(<row29>)))]
* where ['''acos()'''](https://wiki.geogebra.org/en/Predefined_Functions_and_Operators) returns the arccosine (cos<sup>-1</sup>)
* and '''[<nowiki>If[ <Condition>, <Then>, <Else> ]</nowiki>](https://wiki.geogebra.org/en/If_Command)''' returns <Then> if condition evaluates to true, and <Else> if it evaluates to false.
|Used to calculate mean anomaly of AN. [More about eccentric anomaly calculation here.](https://en.wikipedia.org/wiki/Eccentric_anomaly)
|-
|31
|M.Anom of AN (for time to AN)
|Mean anomaly of Ascending Node (measured with respect to Pe)
|=<row30> - <row8> sin(<row30>)
|Used to calculate time to AN. [More on mean anomaly calculation here.](https://en.wikipedia.org/wiki/Mean_anomaly)
|-
|32
|DN
|Descending Node
|=If[<row9> ≠ 0, Element[{Intersect[<refPlane>, <row23>]}, 2], Point[<row23>, (<row10> + π) / (2π)]]
* '''[<nowiki>Intersect[ <Object>, <Object> ]</nowiki>](https://wiki.geogebra.org/en/Intersect_Command)''' returns a list of the intersection points of two objects
* '''[<nowiki>Element[ <List>, <Position of Element n> ]</nowiki>](https://wiki.geogebra.org/en/Element_Command)''' yields the n<sup>th</sup> element of the list (1-index)
* '''[<nowiki>Point[ <Object>, <Parameter> ]</nowiki>](https://wiki.geogebra.org/en/Point_Command)''' returns a point on the object with given [path parameter](https://wiki.geogebra.org/en/PathParameter_Command)
* and '''[<nowiki>If[ <Condition>, <Then>, <Else> ]</nowiki>](https://wiki.geogebra.org/en/If_Command)''' returns <Then> if condition evaluates to true, and <Else> if it evaluates to false.
|For planets, <refPlane> is '**xOyPlane**' (z=0). For moons, <refPlane> is <row24> of parent column.
|-
|33
|'''CELESTIAL BODIES & LOCATIONS'''
|'''-'''
|'''-'''
|'''-'''
|-
|34
|M.Anom at UT
|Mean anomaly at given time
|=Mod[<row14> + <row13> UT, 2π]
* where '''UT''' is a Number object in the model representing the elapsed time in the game, in seconds (see Algebra Pane)
* and '''[<nowiki>Mod[ <Dividend Number>, <Divisor Number> ]</nowiki>](https://wiki.geogebra.org/en/Mod_Command)''' yields the remainder when dividend number is divided by divisor number.
|Used to calculate eccentric anomaly of body at given time.
|-
|35
|E.Anom at UT
|Eccentric anomaly at given time
|=Iteration[M - (M - <row8> sin(M) - <row34>) / (1 - <row8> cos(M)), M, {<row34>}, 20]
* where '''[<nowiki>Iteration[ <Expression>, <Variable Name>, ..., <Start Values>, <Number of Iterations> ]</nowiki>](https://wiki.geogebra.org/en/Iteration_Command)''' iterates the expression <number of iterations> times using the given Start Value for each Variable. <Start Values> is given as a list (surrounded by {curly braces}) even if there is only one Value.
|Used to calculate body position at given time. [More on this calculation here](https://en.wikipedia.org/wiki/Eccentric_anomaly#From_the_mean_anomaly), as well as [here](http://www.orbiter-forum.com/showthread.php?t=26682). Choice of 20 iterations is largely arbitrary.
|-
|36
|Position at UT
|Body position at given time
|=Point[<row23>, <row35> / (2π)]
* where '''[<nowiki>Point[ <Object>, <Parameter> ]</nowiki>](https://wiki.geogebra.org/en/Point_Command)''' returns a point on the object with given [path parameter](https://wiki.geogebra.org/en/PathParameter_Command)
|Eccentric anomaly, not true anomaly, is used to define body's position on orbit, as GeoGebra draws ellipses with respect to the centre, and not the foci.
|-
|37
|Body Sphere
|Sphere with body's equatorial radius
|=Sphere[<row36>, <row15>]
* where '''[<nowiki>Sphere[ <Point>, <Radius> ]</nowiki>](https://wiki.geogebra.org/en/Sphere_Command)''' creates a sphere with centre at point and given radius.
|
|-
|38
|Atmo Sphere
|Sphere with body's equatorial radius plus atmosphere height
|=Sphere[<row36>, <row15> + <row16>]
* where '''[<nowiki>Sphere[ <Point>, <Radius> ]</nowiki>](https://wiki.geogebra.org/en/Sphere_Command)''' creates a sphere with centre at point and given radius.
|
|-
|39
|SOI Bubble
|Sphere with radius of body's sphere of influence
|=Sphere[<row36>, <row17>]
* where '''[<nowiki>Sphere[ <Point>, <Radius> ]</nowiki>](https://wiki.geogebra.org/en/Sphere_Command)''' creates a sphere with centre at point and given radius.
|
|}