# Elemental Dice · Tabletop Simulator

Each numbered PNG corresponds to the same-numbered page of MySixCubes.pdf. All six dice use the same chamfered mesh. The Blender scene includes all six textured dice and is editable.

## Import the set

1. Extract the ZIP. Open a table in Tabletop Simulator and select **Objects → Components → Custom → Custom Model**. Place the object on the table to open the import dialog.
2. In **Model/Mesh**, browse to **Die.obj**. In **Diffuse/Image**, select **Die-01.png**. In **Collider**, choose **Die.obj** again to give the rolling surface the same chamfer as the visible die.
3. Set **Type** to **Dice**, leave **Non-Convex** unchecked and **Normal/Bump** empty, then click **Import**. For multiplayer, choose **Cloud** when prompted for the OBJ and PNG so everyone can load the assets.
4. Repeat for **Die-02.png** through **Die-06.png**, reusing the mesh and collider. Name the dice **Die 01** through **Die 06**. Hover over each die and press **R** to roll.

## Make the reported value match the pips

For each die, select **Gizmo → Rotation Value**. Examine any existing entries and edit or remove mismatches. Turn the die until the one-pip face is level and facing up. Click the red **+**, enter **1**, and click the red arrow to copy the object's current rotation. Confirm the entry. Repeat for values 2 through 6 with the matching face up. Verify by hovering over the die and pressing each number key. Save the table after configuring all six dice.

Use this reference if the symbols are easier to distinguish at your zoom level. Columns follow the unfolded PDF, from the top flap through the middle row, then the two lower flaps.

| Die | Top | Left | Center | Right | Below center | End flap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 01 | 2 | 3 | 1 | 4 | 5 | 6 |
| 02 | 3 | 1 | 2 | 6 | 4 | 5 |
| 03 | 1 | 2 | 3 | 5 | 6 | 4 |
| 04 | 5 | 6 | 4 | 1 | 2 | 3 |
| 05 | 6 | 4 | 5 | 3 | 1 | 2 |
| 06 | 4 | 5 | 6 | 2 | 3 | 1 |

[Custom Model guide](https://kb.tabletopsimulator.com/custom-content/custom-model/) · [Rotation Value guide](https://kb.tabletopsimulator.com/game-tools/gizmo-tool/#rotation-value) · [Asset importing](https://kb.tabletopsimulator.com/custom-content/asset-importing/)
