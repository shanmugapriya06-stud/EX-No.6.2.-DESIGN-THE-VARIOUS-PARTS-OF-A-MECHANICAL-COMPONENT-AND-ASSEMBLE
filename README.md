# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE: 30/11/26
## NAME: SHANMUGAPRIYA R P
## REFERENCE NO : 26009333


## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1.  Open the AutoCAD application and go to the Create Sketch option. Before starting the 3D design, convert the workspace from Part Design to Hybrid Design.

2. Component 1 (Seat/Base): Select the Top Plane and click Create Sketch. Using the 2-Point Rectangle tool, draw a rectangle of 47 mm × 50 mm. Apply the dimensions using the Sketch Dimension tool and click Finish Sketch.

3. Select the Extrude command, choose the rectangle profile and enter 6 mm. Select New Component under the Operation option and click OK. This creates the seat.

    <img width="311" height="312" alt="Screenshot 2026-12-05 143954" src="https://github.com/user-attachments/assets/5532a22d-2092-45ff-8050-9f545122bd85" />

   
4. Component 2 (Left side – Back Post and Rear Leg): Select the Left Plane and click Create Sketch. Using the Line tool, draw the side profile of the rear leg and back post as one continuous shape. Apply the dimensions given in the drawing: 40 mm (leg height), 6 mm (width), 40 mm and 56 mm (back post height).

5. Use the Fillet tool to round the top corners of the back post with R2 and R3. Click Finish Sketch.

<img width="432" height="312" alt="Screenshot 2026-12-05 141709" src="https://github.com/user-attachments/assets/c9df1fcd-de33-4766-bb5b-d4ab58736d1b" />

6. Select Extrude, choose the profile and enter 6 mm. Select New Component and click OK.


7. Slots : Select the inner face of the component and click Create Sketch. Draw a 4 mm × 4 mm rectangle at 20 mm above the seat. Draw another 4 mm × 4 mm rectangle 16 mm above the first one. Click Finish Sketch.


8. Select Extrude, choose both rectangles and set the operation to Cut with a depth of 4 mm. Click OK. These slots are used to fix the ladder slats.

9. Component 3 (Right side – Back Post and Rear Leg): Select the Right Plane and click Create Sketch. Repeat the same steps as the left side using the same dimensions and R2 and R3 fillets. Extrude the profile by 6 mm using New Component.

10. Repeat the slot-making process to create two 4 mm × 4 mm slots on the inner face.

11. Component 4 : Select the Front Plane and click Create Sketch. Draw a rectangle of 35 mm × 4 mm and click Finish Sketch.


12. Select Extrude and enter 4 mm. Choose New Component and click OK.

13. Select the slat component in the Browser panel and press Ctrl + C followed by Ctrl + V to create the second slat. Use the Move command to place it in the correct position.

14. Component 5 (Front Legs): Select the Front Plane and click Create Sketch. Draw a rectangle of 6 mm × 40 mm using the dimensions from the drawing. Click Finish Sketch.

15. Select Extrude and enter 6 mm. Choose New Component and click OK.

16. Select the front leg component and press Ctrl + C followed by Ctrl + V to create the second front leg.

17. Assembly: Go to the Assemble menu and select Joint. Select the two faces to be joined, such as the slat end face and the slot face of the back post. Set the Joint Type to Rigid and click OK.

    <img width="286" height="567" alt="Screenshot 2026-12-05 234149" src="https://github.com/user-attachments/assets/945c46ee-811f-48e4-8ded-3b1e308d90e8" />
    
18. Repeat the same process to join the seat, rear legs, front legs and both slats. Make sure all the components are properly fixed and do not move.

19. Final Drawing: After completing the assembly, go to the Drawing workspace and create the drawing using ISO standard format. Add the front, side and isometric views with their dimensions. Check all the views and save the final drawing.



## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="997" height="761" alt="image" src="https://github.com/user-attachments/assets/12ae2b45-fec1-4a0e-9106-3c18249d0bb5" />

## DRAWING:

<img width="1392" height="816" alt="image" src="https://github.com/user-attachments/assets/eb3b36e2-20e6-4e6d-b0e0-3f4dfe140f18" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
