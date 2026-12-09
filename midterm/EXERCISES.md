# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Dirk van de Ruit
**Student number:** s2508303
**Date:** _submission date_

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [X] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing existing data from AHN and 3DBAG

**Result**
The resulting output can be found in figures/track-a/Exercise1. These include the png file for part for the first part about AHN data and the Blender model .obj file and a screenshot that shows what the model looks like from the 3DBAG data.
![Exercise A1 result](figures/track-a/Exercise1/R_34FN2.png)
![Exercise A1 result](figures/track-a//Exercise1/Exercise1BlenderModelScreenshot.png)


**Reflection**
Findings: There are a LOT of options in TerreSculptor, and also a lot of file types. Navigating this for the first time can be overwhelming, but the instructions were clear. My median values for the Blender model are different to those in the tutorial, likely due to which of the two models it sees as the master one when merging. 

- **What did you do?**
For the first part I used the TerreSculptor programme to develop terrain using existing AHP data from the Netherlands. The taken steps to get to the final model include adjusting the spacing, cropping, modifying altitude (not necessary but to get a feel I changed it to 90%), and ensure usability in Unreal Engine. For the second part 3DBAG data was used in the Blender programme to create a 3D model of buildings by transforming the medians, merging two 3DBAG .obj files, separating them and exporting the model. 
- **What did you struggle with, and how did you solve it?**
Because the exercises provided a step-by-step guide, I did not necessarily struggle with following them. However, if the steps were not spelled out I would have likely had a hard time figuring these things out, as they were not always intuitive, and the programmes have a lot of options. An interesting next step would be to see how to combine the building and terrain maps. 
- **How useful is it for your own digital twin? Will you use it in your final?**
This was quite useful, because it showed me the available data when it comes to the Netherlands. I will most likely program with GeoJSON, so the TerreSculptor tool I will not use, but the AHN and 3DBAG data is very useful to know. Since I have never really designed anything the things are not yet intuitive and doing something manually will take a lot of time, so I will look to use code, also since it is more useful for the rest of my studies. For my thesis I will look at marginalization of communities in Italy (Piemonte) or the Netherlands, currently not yet known. Knowledge of these modeling tools could provide useful. 

### Exercise A2: Making a 2D building plot in QGIS and exporting it to Blender

**Result**
The results can be found in ![Exercise A2 result](figures/track-a/Exercise2/). Specifically, two screenshots, one for the QGIS model and one for the final Blender model, as well as the final Blender model. In this assignment I got a bit familiar with QGIS and more familiar with Blender. I decided to make the building slightly different to the tutorial to play around with the features, but apart from a different shape and slightly wider building width as opposed to the water there is not much different. 

![Exercise A2 result](figures/track-a/Exercise2/Exercise2QGIS_Screenshot.png)
![Exercise A2 result](figures/track-a//Exercise2/Exercise2BlenderModelScreenshot.png)

**Reflection**

- **What did you do?**
I used OpenStreetMap within QGIS to develop a fitting outline for a new Campus building which has a reservoir of water inside of it, and a drain connection to the water for this reservoir. This was done by creating layers and using difference, the exporting shapefile files to use in Blender. In Blender, the two water segments were merged, then the building faces were reconstructed to only include the building and not the reservoir. Lastly an image of the Campus was put underneath.
- **What did you struggle with, and how did you solve it?**
The first time I tried it I did not use the difference in QGIS. However, I was looking how to fix it within Blender, so this did not work. I solved it by starting over, which was quite doable because I could skip all installation steps. This time I followed the steps better, and I was able to perform it as was the idea. 
- **How useful is it for your own digital twin? Will you use it in your final?**
Probably not, as it is a 2D model and not 3D. Additionally, Blender is something that I find challenging, and also not very interesting to be very honest. More reflection and usefulness I will discuss in the next exercise which builds on this. 

### Exercise A3: Creating a 3D building in Blender

**Result**
The results can be found in ![Exercise A3 result](figures/track-a/Exercise3/). 
Specifically, a screenshot of the Blender model and the FBX export of this model. In this assignment we used the basis from exercise 2 to create a building where I could be creative in the design. By adding different colours, differing windows, level height, etc. I have diversified the building to make it more interesting (not more aesthetic I must say). 

![Exercise A3 result](figures/track-a/Exercise3/Exercise3BlenderModelScreenshot.png)
![Exercise A3 result](figures/track-a//Exercise3/NewCampusBuilding.fbx)

**Reflection**

- **What did you do?**
  Continuing with the model we made in Blender for exercise 2 we transformed the shape into an actual building. Most of this is done by manipulating the edges, subdividing parts, extruding, and choosing materials. I made a list of different materials, including Windowframe 1 and 2, Glass, Concrete, Overhang, DoorFrame, Roof, and Colourful material (to make it a bit more interesting). 
- **What did you struggle with, and how did you solve it?**
I had quite a lot of issues in this exercise, as I did and do not find the Blender software intuitive. It's mostly unclear what the issues are. Sometimes the outsides are oriented wrong, other times you select faces instead of edges, but these are pretty easy to solve. However, I found it most difficult to reverse changes once they were made. For example, if you forget to assign window frame material and start making the actual windows you can not simply change this after. This was highlighted in the exercise as well, but it is frustrating. Additionally, I did not add a canopy for the door, because I do not know how that works. The camera of Blender is something I struggle with as well, and the map of the university campus is only visible if you click on the Z in the orientation window. 
I mostly struggled with how time-consuming it was to change every part of the building manually. I wish there was a function where you could select several edges on different sides and subdivide them not by the amount of cuts per face (which it does now), but instead with a certain amount of space per cut. This way you could do several walls at the same time. 
- **How useful is it for your own digital twin? Will you use it in your final?**
I don't think I will be using any of this. My digital twin will not use any modeling, as this is neither my interest nor my strength. Although I do realize that I am doing these exercises instead of track B, but I realized that a bit late. 

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
