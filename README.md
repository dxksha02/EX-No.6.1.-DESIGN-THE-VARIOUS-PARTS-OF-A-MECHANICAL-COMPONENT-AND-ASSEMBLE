# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 24/11/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 


## PROCEDURE:

Base plate sketch (Sketch1):

1. A new design was opened in the Design workspace, and a New Sketch was started on the 
Top (XY) Plane.

2. The outline of the base plate was drawn with the Line tool, and the horizontal centre line 
was placed along the X-axis (origin line).

<img width="534" height="408" alt="image" src="https://github.com/user-attachments/assets/88ac1ac8-b33b-4895-9e1c-d78577d6681f" />


4. Using the Sketch Dimension tool, the top edge was dimensioned as 22.00mm, the slanted 
side edge as 20.00mm, and the vertical height from the origin line to the top edge as 
17.60mm.

5. The right vertical edge was set to 30.30mm and the lower vertical edge to 14.10mm. The 
slanted edge at the bottom was set to 18.85mm, and the bottom edge to 15.98mm.

<img width="594" height="486" alt="image" src="https://github.com/user-attachments/assets/38c84363-f471-4205-b45f-9b7c88ab4853" />



6. Using the Center Diameter Circle tool, a circle of Ø17.00mm was made and positioned 
13.00mm from the left edge on the origin line.

7. Using the Center Diameter Circle tool, six mounting holes of Ø3.00mm were made. Two 
were placed at the top, 4.00mm from the top edge and 5.00mm apart. Two were placed 
at the bottom, 4.00mm from the bottom edge, with a 2.75mm offset. Two were placed on 
the side edges, 7.00mm from the edge and 10.30mm away from bottom edge of the 
30.30mm line.

8. The sketch was checked in the Sketch Palette (Status: Under-Constrained), and Finish 
Sketch was clicked.


<img width="396" height="471" alt="image" src="https://github.com/user-attachments/assets/21924db3-72c1-4f59-8b80-69ad6f2c7ae0" />


9. The Extrude command was selected from the Create panel, and the base profile was 
selected, leaving the Ø17.00mm circle and the Ø3.00mm holes as open regions.

10. Start was set to Profile Plane, Direction to One Side, Extent Type to Distance, and 
Distance to 3 mm.

11. Operation was set to New Body, and OK was clicked. The body was renamed BASE:1 in 
the Browser.

Spur Gear (sketch 2):

1. The Spur Gear add-in was opened (Utilities tab → Add-Ins → Spur Gear). The number of 
teeth was set to 24, and a gear component was generated at the origin.

2. The add-in created the Spur Gear 24 teeth:1 component, and enter the details given in 
the picture above. . Its timeline includes the Base Circle, Extrude1, Gear Tooth, Extrude2, 
Fillet1, C-Pattern1 and Diametral Pitch Circle features.

3. A new sketch was created on the gear's top face, and the gear was shown in Top view.

4. The Center Diameter Circle tool was used to make a Ø3.00mm hole, placed 31.00mm 
horizontally from the gear centre (origin) using the Sketch Dimension tool.

5. A Ø8.00mm circle was made concentric with the hole, so that the end of the arm was 
rounded.

6. Two Lines were drawn tangent to the Ø8.00mm arc, using the Tangent constraint, and 
extended toward the gear teeth.

<img width="323" height="506" alt="image" src="https://github.com/user-attachments/assets/fe4e7823-a1ee-4abc-afdf-ef3c4e5c789a" />


7. Trim the excess line.

<img width="322" height="400" alt="image" src="https://github.com/user-attachments/assets/0759a727-bbbc-49ba-9bd0-aa8ebabb73ec" />


8. The arm outline was closed at the gear end so that it followed the tooth profile. Finish 
Sketch was then clicked.

9. The Extrude command was used, and the arm profile was selected.

10. Distance was set to −3.00 mm so that the arm lay in the same thickness as the gear.

11. Operation was set to Join, and OK was clicked. The arm and the gear became a single 
body.

Gear join (sketch 3):

1. A new sketch was started on the Top Plane, and the other bodies were hidden.

2. Two circles of Ø7.00mm were drawn at the ends of the link, and a Ø3.00mm hole was 
drawn concentric inside each using concentric circle constraint.

<img width="498" height="295" alt="image" src="https://github.com/user-attachments/assets/99412e87-781a-4033-a493-1f7042a25854" />



3. The distance between the two circle centres was set to 31.00mm using the Sketch 
Dimension tool.

4. Two horizontal Lines, offset 1.50mm from the centre line, were drawn tangent to both 
Ø7.00mm circles. This formed a bar of 3.00mm width, and Finish Sketch was clicked.

5. The gear join profile was selected in the Extrude command.

6. Distance was set to 3 mm, and Operation was set to New Body.

7. OK was clicked, and the body was renamed GEAR JOIN:1.

Clamp (sketch 4):

1. A new sketch was made on the Top Plane. A slot shape is made using the slot constraint,  
with two Ø3.00mm holes was drawn, with a Ø10.00mm circle forming the rounded end of 
the slot.

<img width="356" height="405" alt="image" src="https://github.com/user-attachments/assets/3cce57f7-3264-4d0b-a9e1-cebda5ea4b77" />


2. The jaw arm was drawn with the Line tool, starting tangent to the slot. The arm length was 
dimensioned as 34.39mm, and the bend angle as 157.7° using the Angular Dimension.

3. A 1.95mm offset was applied, and Finish Sketch was clicked.

4. The Extrude command was used, and the clamp profile was selected, leaving the two 
Ø3.00 holes open. Distance was set to 3 mm.

5. Operation was set to New Body, and OK was clicked. The body was renamed CLAMP:1.

Assembling:


1. Copy paste all the components we made except for the base, and name them SPUR 
GEAR:2, GEAR JOIN:2, and CLAMP:2.

2. The BASE:1 body was made visible again, and all components were arranged in the Top 
view.

3. In the Assemble panel, Joint was used to define the connections. The gears were meshed 
with each other, and the gear, link and clamp were connected using revolute joints at the 
Ø3.00mm holes. 

4. While you are in the joint constraint, select the edges of the 2 joints and, go to motion, 
and set motion to revolute along the z-axis

<img width="421" height="452" alt="image" src="https://github.com/user-attachments/assets/435c4740-a940-49d9-b29a-c3125ff9abc2" />


<img width="339" height="544" alt="image" src="https://github.com/user-attachments/assets/7d60f2f7-e67f-4c89-b104-b0fd6528b118" />


<img width="471" height="513" alt="image" src="https://github.com/user-attachments/assets/e9121672-acf9-43c4-986c-0657d5ded821" />


## RESULT:


<img width="960" height="486" alt="image" src="https://github.com/user-attachments/assets/6a5329ea-d550-4b6b-943e-d94269471b13" />


## OUTPUT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
