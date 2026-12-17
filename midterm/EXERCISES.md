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

### Exercise A4: OSM To 3D Model

**Result**
The results can be found below. They contain the Blender fbx exported model and the QGIS model with screenshots below. In the first part I made the QGIS model from RoadNetwork within a project boundary set up in QGIS. I saved all shapefiles and in Blender have turned it into a FBX export. 

[![Exercise A4 - Blender model](figures/track-a/Exercise4/Exercise4%20Blender%20model.png)](figures/track-a/Exercise4/Exercise4%20Blender%20model.png)
[![Exercise A4 - QGIS model](figures/track-a/Exercise4/Exercise4%20QGIS%20Model.png)](figures/track-a/Exercise4/Exercise4%20QGIS%20Model.png)
- [Download the QGIS project](figures/track-a/Exercise4/CAMPUS%20ROAD%20NETWORK.qgz)
- [Download the FBX model](figures/track-a/Exercise4/CampusRoadNetwork.fbx)

**Reflection**

- **What did you do?**
Most of the time I spent on this exercise was in QGIS. Of course there was already some work in QGIS from an earlier exercise, so it was not completely new. Most of the work followed the same pattern: selecting a certain set of features, creating a buffer, and then setting the Buffered variable to 1 to make sure that parts are not buffered more than once. In Blender I performed some minor changes, extruding, smart UV project and recalculating outside before exporting a FBX file. 
- **What did you struggle with, and how did you solve it?**
In the QGIS program there were a few steps that you had to take each time to create a new buffer layer, where it was quite easy to make a mistake. For example, when creating the buffer you need to select "only features selected". Most of the times this went fine, but when you do several actions it can easily go wrong once or twice. Something similar was the case with setting buffered to 1, which is easy to forget and not very easy to check in my opinion. I solved it by checking everything at the end by viewing the layers. 
I also didn't realize that the shapefile layers were temporary and not permanent, so I had saved the QGIS file but not the shapefile layers. Unfortunately I found that this was not reversible, so I solved it by recreating the layers, and making sure that I did 
- **How useful is it for your own digital twin? Will you use it in your final?**
I am not sure, creating the boundary was definitely interesting, and something close to that could be useful for my final. 

### Exercise A5: Using Twinmotion to visualise data

**Result**
The results can be found below, consisting of a screenshot in the TwinMotion program, the TwinMotion project itself, and the video that I have made. 

[![Exercise A5 - Twinmotion screenshot](figures/track-a/Exercise5/Exercise5%20Twinmotion%20screenshot.png)](figures/track-a/Exercise5/Exercise5%20Twinmotion%20screenshot.png)
Link to the TwinMotion file: https://drive.google.com/file/d/1zoJ0AAS5k4RU-2-QQImIg66KFPbuCXZg/view?usp=sharing
[Exercise A5 - Twinmotion video](figures/track-a/Exercise5/Video1.mp4)

**Reflection**

- **What did you do?**
  The data from previous exercises was combined to create one map of the campus with roads, buildings, and the newly created building. Lastly it was concluded by making a video within the software. 
- **What did you struggle with, and how did you solve it?**
 The most difficult thing is that the tutorial explanations were done in a completely different version of Twinmotion, therefore making it very hard to find things that were otherwise in a completely different spot. I mostly solved this by asking AI, but still found it very hard at times to know what I had to do. I struggled a lot with getting the road network on top of the terrain, because I simply could not where certain bodies of water were. Because of this I tried to put it in a similar spot as the tutorial, but on the video you can see that it unfortunately does not match.

- **How useful is it for your own digital twin? Will you use it in your final?**
After these exercises I know that I will not be using these tools, so this one is probably not something I will use. However, it will be nice to have a demo for my final digital twin, so having some experience there is useful. However, it also is not something I can see myself using for the rest of my studies or thesis, so it is not something that I will focus on. Instead, I will be looking into programming most things as opposed to designing manually, which is neither something I really like doing or am good at. 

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
