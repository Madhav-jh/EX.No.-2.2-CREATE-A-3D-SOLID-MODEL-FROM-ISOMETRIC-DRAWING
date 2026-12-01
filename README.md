# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload


##PROCEDURE:
1. Launch Autodesk Fusion 360, start a new Part Design file, and set the working units to millimetres (mm).
2. Choose Create Sketch and select the XY plane, which provides the top-view sketching surface.
3. From Create ® Slot ® Center-to-Center Slot, make the elongated base outline. Set its width to 36 mm (R18 at
each rounded end) and keep 56 mm between the end centres. Then use Create ® Circle ® Center Diameter
Circle to place a Ø16 mm circle at the centre of each rounded end.
<img width="611" height="418" alt="Screenshot 2026-12-01 125358" src="https://github.com/user-attachments/assets/f82edce4-27dc-4add-811f-3a0a5cd02aa2" />
4. Finish the sketch and start Create ® Extrude. Select only the slot-shaped region, leaving both circular regions
unselected so they remain as holes. Extrude the base upward by 8 mm and confirm with OK.
<img width="597" height="501" alt="Screenshot 2026-12-01 125409" src="https://github.com/user-attachments/assets/01fed62f-7051-40b0-9cb0-1226a6ca9a02" />
<img width="458" height="552" alt="Screenshot 2026-12-01 125416" src="https://github.com/user-attachments/assets/4e62467f-a53f-4de3-9865-78086e71ef9a" />
6. Select the upper face of the base and begin another sketch. Use Create ® Two-Point Rectangle to draw a 40
mm × 10 mm rectangle between the two holes, with its longer side parallel to the long side of the slot. Apply a sketch
dimension so the horizontal distance from the centre to the 10 mm side is 8 mm.
7. Finish the sketch, extrude the rectangular region upward by 32 mm, set the operation to Join, and accept the
feature to create the upright support.
<img width="480" height="470" alt="Screenshot 2026-12-01 125423" src="https://github.com/user-attachments/assets/4290431e-8487-41b9-9747-694a4d5f9673" />
<img width="480" height="465" alt="Screenshot 2026-12-01 125429" src="https://github.com/user-attachments/assets/167f8b41-c7ca-41bc-af49-c61c7fb2f3b8" />
8. Select the top face of the horizontal arm and create a sketch. Draw a 32 mm line from the midpoint of the outer
edge of the 40 mm × 10 mm rectangle. At the endpoint outside the sketch, create two concentric circles with
diameters Ø30 mm and Ø20 mm.
9. Draw a line from each end of the rectangular profile so that both lines touch the outer circle. Apply the Tangent
constraint between each line and the circle. Use Trim to remove the extra line portions extending beyond the circle
and the lower part of the Ø30 mm circle.
<img width="937" height="647" alt="Screenshot 2026-12-01 125450" src="https://github.com/user-attachments/assets/03387dd9-e033-4e02-8b93-d759fc307f9e" />
10. Finish the sketch and extrude the newly formed region, keeping the inner circular area unselected. Set the
extrusion distance to 10 mm in the downward direction, retain Join as the operation, and click OK.
11. Select the newly extruded region and start a sketch on it. At the centre of its circular opening, draw two concentric
circles having diameters Ø20 mm and Ø30 mm.
<img width="476" height="488" alt="Screenshot 2026-12-01 125457" src="https://github.com/user-attachments/assets/d5d03414-7212-41af-b0b7-ae0e0b7046e5" />
<img width="681" height="478" alt="Screenshot 2026-12-01 125510" src="https://github.com/user-attachments/assets/c6b9075f-11d9-4b6e-8d6c-476898978e91" />
12. Finish the sketch. Extrude the ring-shaped circular profile while excluding the inner circle. Enter 10 mm as the
upward extrusion distance, choose Join, and confirm.
13. Select the base plate (slot profile) and create a sketch. Draw a centre rectangle from the midpoint of the lower
side of the slot, with a length of 12 mm and a breadth of 52 mm. Choose Modify ® Trim and remove the rectangle
portions lying outside the slot boundary.
14. Finish the sketch, select the new rectangular profile, and extrude it to a height of 32 mm. Click OK.
<img width="527" height="417" alt="Screenshot 2026-12-01 125517" src="https://github.com/user-attachments/assets/56c435c5-8c43-40c3-bfc1-fb25a3a00e41" />
<img width="708" height="422" alt="Screenshot 2026-12-01 125523" src="https://github.com/user-attachments/assets/23a4e861-6421-42a0-9755-c7f65e2366ba" />
15. Open Modify ® Chamfer and apply the chamfer to the sharp edges: use 26 mm at the top edge and 32 mm at
the bottom edge.
<img width="621" height="448" alt="Screenshot 2026-12-01 125531" src="https://github.com/user-attachments/assets/e891cde2-719b-4446-8845-e161514f8fa4" />
<img width="603" height="518" alt="Screenshot 2026-12-01 125540" src="https://github.com/user-attachments/assets/f410280d-1f32-4e1f-8bfa-16079d87cda1" />
16. To prepare the engineering drawing, go to Design ® Drawing ® From Design after completing the 3D model.
17. Select the required drawing standard, sheet dimensions, and orientation. Insert the base view of the model onto
the sheet.
18. Choose Projected View, select the base view, and move the pointer in the appropriate directions to position the
front, side, and top views.
19. Add an isometric view in an unused area of the drawing sheet to show the completed solid clearly.
20. Use the Dimension tool to place the necessary measurements and notes, including Ø30 mm, Ø20 mm, Ø16 mm,
R18, 56 mm, 40 mm, 32 mm, 12 mm, and the thickness values.
<img width="776" height="562" alt="Screenshot 2026-12-01 125551" src="https://github.com/user-attachments/assets/d44c3db8-e8cd-4f75-8a8a-beae31a51e2d" />

Output:
<img width="682" height="753" alt="Screenshot 2026-12-01 125601" src="https://github.com/user-attachments/assets/c30a0ad3-09c1-4894-b1ba-7d703ad6b1d9" />
<img width="970" height="736" alt="Screenshot 2026-12-01 125617" src="https://github.com/user-attachments/assets/c0009748-4c40-487e-b855-036a2b199d0b" />

## RESULT: 
Thus, the 3D model is created from given isometric drawing.


