# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## Name :Hasini P
## Ref.no :26018235
## Date :3/11/2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### Starting AutoCAD and Setting the Workspace

1. Open AutoCAD software and create a new drawing using the New Drawing option.
2. Type UNITS in the command line and press Enter. Select Decimal as the unit type.
3. Set the insertion scale to Millimeters (mm) and click OK.
4. Change the workspace to 3D Modeling using the workspace switcher.
5. Select the Top View and set the drawing limits according to the given dimensions.

<img width="288" height="302" alt="edm (12)" src="https://github.com/user-attachments/assets/aa218faa-ca55-4993-95c5-21a2b5cc4d45" />

### Creating the Base Profile

1. Select the XY Plane and use the RECTANGLE command to draw the base profile.
2. Set the overall base length as 420 mm and the width as 150 mm.
3. Use the LINE command to mark the centre positions of the holes.
4. Maintain the hole centre distance of 300 mm between the two end holes.
5. Use the FILLET command with a radius of 60 mm (R60) to create the rounded end profiles as shown in the drawing.

### Creating the Main Arch Profile

1. Select the Front View and use the LINE command to draw the bottom reference line.
2. Draw the outer curved profile using the ARC command.
3. Set the outer arch radius to 110 mm (R110) as specified in the drawing.
4. Draw the inner rectangular opening with a width of 120 mm using the RECTANGLE command.
5. Maintain the base thickness as 30 mm and check the overall height as 110 mm.

<img width="617" height="617" alt="edm (7)" src="https://github.com/user-attachments/assets/02b7373b-1475-4215-b613-b8d478d84bf0" />

### Creating the 3D Solid Model

1. Select the completed outer arch profile and make sure that the boundary is a closed profile.
2. Type EXTRUDE and press Enter to convert the 2D profile into a 3D solid.
3. Enter the extrusion distance as 150 mm according to the side view.
4. Use the UNION command to join the required solid portions into one model.
5. Check the model using the 3D Orbit command and observe the front, top and side views.

### Creating the Mounting Holes

1. Select the top surface of the model and use the CIRCLE command to create the first mounting hole.
2. Set the diameter of the two end holes as Ø40 mm.
3. Position the end-hole centres according to the 300 mm centre-to-centre distance.
4. Draw the middle hole at the centre position and set its diameter as Ø20 mm.
5. Use the CYLINDER and SUBTRACT commands to create the required holes through the solid.

<img width="1051" height="602" alt="EDM" src="https://github.com/user-attachments/assets/5377b121-9449-4a5b-8383-7c22e6e37415" />

### Creating the Inner Opening and Finishing

1. Select the inner opening area and check its width as 120 mm.
2. Use the BOX command to create a cutting solid for the required rectangular opening.
3. Position the cutting solid correctly according to the front and side views.
4. Apply the SUBTRACT command to remove the unwanted material from the main solid.
5. Check the bottom opening height as 60 mm and confirm the base thickness as 30 mm.

### Checking the Dimensions and 3D Views

1. Use the DIMLINEAR command to verify the overall length of 420 mm.
2. Check the overall width of 150 mm and overall height of 110 mm.
3. Verify the arch radius as R110 mm and rounded end radius as R60 mm.
4. Check the hole diameters as Ø40 mm and Ø20 mm, and verify the inner opening width as 120 mm.
5. Change the visual style to Shaded with Edges and inspect the model using different 3D views.

<img width="466" height="380" alt="edm (13)" src="https://github.com/user-attachments/assets/158aa321-ad69-486e-93bd-d7277625a34d" />

### Saving the Final 3D Model

1. Type ZOOM and select EXTENTS to fit the complete model on the screen.
2. Select the SW Isometric View to observe the final 3D shape clearly.
3. Apply a suitable solid colour using the Properties panel.
4. Check all the curves, holes, openings and dimensions before completing the model.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:

<img width="1907" height="923" alt="edm-ex3 2d1" src="https://github.com/user-attachments/assets/335762d4-8e71-436a-807e-97430ef7d18a" />

<img width="1026" height="730" alt="edm-ex3 2d2" src="https://github.com/user-attachments/assets/4ebe5bb5-61d6-4e60-9cf1-5ad9a20bcc46" />

## RESULT:

Thus, 3D model is created from orthographic projection.
