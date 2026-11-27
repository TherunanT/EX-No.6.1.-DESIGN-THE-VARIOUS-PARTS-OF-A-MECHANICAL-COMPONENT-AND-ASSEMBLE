# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 18-11-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
### Step-1: Start Sketch command and Select the Plane  
1. Open Autodesk Fusion 360.
2. Create a new design file.
3. Change in the Document Settings to Hybrid Design.
4. Click on Create Sketch.
 
 <img width="296" height="370" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/b2f6afb5-6553-47e3-9f87-0a0904a0c549" />

5. Select the Top(XY) Plane.
### Step-2: Create the base component
1. Select the Line  tool from the Sketch toolbar.
2. Draw the sketch of the base component using the line tool.
3. Use the Dimension tool to specify the lines of the sketch.
4. Select Circle > Center Diameter Circle.
5. Draw six circles of diameter 3mm at the required positions.
6. Click Finish Sketch.
	
<img width="261" height="326" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/28d70f19-d4e6-4b33-921b-b828af237d79" />
	  
### Step-3: Extrude the Component
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch ,change the operation to a new component and give the extrude distance as 3mm
3. Press Enter to complete the extrusion.

 <img width="454" height="806" alt="Screenshot      (82)" src="https://github.com/user-attachments/assets/69d8675a-c248-45e9-85fa-3a923a4d9710" />

### Step-4: Create a spur gear
1. Click Automation >Add Ins >Scripts and Add Ins and select Spur Gear.
2. Set Gear Module= 1.125, Gear Thickness= 3mm, Root Fillet Radius= 0.1mm, Hole Diameter=3mm and press enter.
3. Click Create Sketch and Select the surface of the Gear.
4. Select the Slot  > Center to Center Slot  tool from the Sketch toolbar.
5. Draw the slot with the distance between the points as 31mm.
6. Set the slot diameter to 8mm.
7. Select Circle > Center Diameter Circle.
8. Draw two circles of diameter 3mm with the two points on the slot as center.
### Step-5: Extrude the Component
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch ,change the operation to a new component and give the extrude distance as 3mm
3. Press Enter to complete the extrusion.
### Step-6: Create the linkage
1. Create a new sketch and Select the top plane.
2. Select Circle > Center Diameter Circle.
3. Draw two circles of diameter 7mm whose centers are 35 mm away from each other.
4. Draw the concentric circle inside those two circles of diameter 3mm.
5. Draw two parallel lines connecting those circles using line tool which are 1.5mm away from the centers of the circles.
6. Using a trim tool, trim the unnecessary parts.
7. Click Finish Sketch.
### Step-7: Extrude the Component
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch ,change the operation to a new component and give the extrude distance as 3mm
3. Press Enter to complete the extrusion.
### Step-8: Create the new component
1. Select the Slot  > Center to Center Slot  tool from the Sketch toolbar.
2. Draw the slot with the distance between the points as 22mm.Set the slot diameter to 10mm.
3. Select Circle > Center Diameter Circle.
4. Draw two circles of diameter 3mm with the two points on the slot as center.
5. Draw the sketch of the finger of length 34.39mm at angle 157.65 degree using the line tool.
6. Click Finish Sketch.

<img width="410" height="513" alt="Screenshot (38)" src="https://github.com/user-attachments/assets/d0aa0bfc-1897-408b-94ee-322519f19af0" />

### Step-9: Extrude the Component
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch ,change the operation to a new component and give the extrude distance as 3mm
3. Press Enter to complete the extrusion.
### Step-10: Joining the Components
1. Click Assemble > Joint and change the motion to revolve.
2. Select the Components to be joined.
3. Join all the components to form the robotic gripper.
4. Set the Motion Limit as 40 degrees.

<img width="453" height="566" alt="Screenshot (109)" src="https://github.com/user-attachments/assets/55f2fa5d-d3fb-482d-a478-1724e4d0f457" />


## OUTPUT:

<img width="1187" height="668" alt="Screenshot (124)" src="https://github.com/user-attachments/assets/b3650b29-e79c-40e9-8834-3aa06555913e" />

<img width="938" height="670" alt="Screenshot (123)" src="https://github.com/user-attachments/assets/019379a7-8a47-4ba7-9655-e18421352c11" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
