# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:07/12/2026

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
step1:Create a New Design & Start a Sketch: Open Autodesk Fusion 360, create a new design file (Ctrl + N), and click the Create Sketch icon in the toolbar to enter the sketching environment.

step2:Select the Sketch Plane: Choose an appropriate reference plane (such as the XZ or YZ vertical plane) so that the profile can be revolved vertically around the central axis.

step3:Draw the 2D Cross-Section Profile: Use sketching tools—specifically Line and Arc (such as 3-Point Arc)—to draw the closed half-section profile of the goblet/glass, including the base, vertical stem, and curved upper bowl walls, along with a vertical centerline for the revolution axis.

![image](https://user-images.githubusercontent.com/113594316/198826239-a3d6ffd5-d409-46b0-ba88-3312e89e9834.png)

step4:Modify and Refine the Sketch Geometry: Use sketch modification tools such as Trim, Offset, Fillet, or Move to clean up intersecting lines, establish uniform wall thickness (e.g., 0.148 at the rim and base), and refine smooth transitions.

![image](https://user-images.githubusercontent.com/113594316/198826244-f377f387-16af-4f89-a57d-1808083ce178.png)

step5:Apply Exact Dimensions & Constraints: Select the Sketch Dimension (D) tool (and Inspect tool to verify measurements) to fully constrain the profile according to the input drawing—setting the total height (3.520), stem height (1.501), bowl height (1.986), base width (1.366), stem thickness (0.123), and inner/outer bowl radii (R2.113 and R2.261).

![image](https://user-images.githubusercontent.com/113594316/198826250-0e2f4985-18d7-4a07-8b1e-9c9fab11ea41.png)

step6:Finalize the 2D Sketch: Verify that all sketch lines are fully constrained (turned black) with a closed blue shaded profile, then click Finish Sketch in the toolbar to return to the 3D solid modeling workspace.

![image](https://user-images.githubusercontent.com/113594316/198826257-ccfcfd0c-040a-459e-bb9f-93c375f9177f.png)

step7:Prepare/Extrude Supporting Features (if applicable): Use the Extrude tool (E) from the Create menu when converting planar closed profiles into 3D solid features or cutting planar sections as required by the model geometry.

![image](https://user-images.githubusercontent.com/113594316/198826270-d55912b8-0a02-4b36-acb2-02e9b4b328fd.png)

step8:Revolve the 2D Profile into a 3D Solid & Create Cut Section: Select the Revolve tool from the Create menu, choose the closed 2D goblet profile as the Profile, select the vertical center line as the Axis, and set the angle to 360° (Operation: New Body) to generate the 3D solid model. Finally, go to Inspect > Section Analysis, select a vertical origin plane passing through the center axis, and click OK to display the cut section view of the solid model.
 
 ![image](https://user-images.githubusercontent.com/113594316/198826282-7a4844a8-0cb2-4573-8940-9a60356b7d04.png)

## INPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## OUTPUT:
<img width="2382" height="1684" alt="4 2" src="https://github.com/user-attachments/assets/7183a3de-3ce8-4b34-92c6-e0b6ca32c56c" />


## RESULT:
Thus, the cut section for solid model is created.


