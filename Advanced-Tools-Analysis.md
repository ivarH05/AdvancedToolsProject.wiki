# Advanced Tools
### Module summary 
The student is introduced to modern and advanced techniques for interactive and graphical applications, including collision
detection algorithms, visibility culling, advanced shader usage, language embedding techniques, and artificial intelligence.

### Industry relevance 
Modern applications require more advanced and new approaches to reach the quality expected by today's market. Additionally,
industry solutions rely on scientific methods for optimization and high-quality graphics. This module will introduce and explain the
fundamentals' basis to prepare students to take on an active role in modern solutions in Creative Media & Game Technologies

***

## Tool, Technology or Technique
Test the performance difference in FPS and RAM usage when rendering objects using the different rendering techniques of having all be their own GameObject, using GPU Instancing, and combining all meshes into one in unity using the High Definition Render Pipeline
What I want to test is what the effect is of three different render techniques; 
-	rendering multiple objects
-	GPU instancing all objects
-	combining all objects into one mesh

and graph the performance in both frames per second, as well as ram usage. To test this I have created a unity project that will go through these 3 techniques with different amount of objects, keep track of the FPS and ram usage over a period of 10 seconds, and save that as a CSV file. I then run a python script that goes over every single one of these files, calculates the average FPS and RAM usage over these 10 seconds, and stores all of those results into one file per test category. 

All of these techniques have different use cases, and while I know of their existence, I have never researched the effect each use has on performance. According to a 2020 paper by Max Turpeinen, there is already a noticeable difference in performance on mobile devices, where a data oriented tech stack, tested using GPU Instancing, has an advantage at pretty much every level of detail, as long as there is little variation in models. And Object oriented programming paradigms only start taking a lead when a lot of variation is in play (Turpeinen, 2020). 

I however want to find the difference with little object variation, and on PC, mainly because I have come across multiple projects where there are a lot of same duplicated objects, and by knowing how to differentiate between good and bad use cases of the three techniques I hope to improve my methods of optimizing games. 

> [!NOTE]
> Measuring will only start after having loaded in all objects, so load times are not accounted for. 
> Before every test phase – testing one technique over a full range of object amounts – I will make sure to:
> -	Restart my pc
> -	Close discord, steam and epic games
> -	The only open program is Unity
> -	Unity will be set to 1920x1080
> -	Maximized screen to reduce the effect of Unity itself
> -	With both of my monitors turned on at all times
 
***

## Data, Result and Analysis
### Cube, 24 vertices

<p float="left">
  <img src="https://github.com/user-attachments/assets/bce7991a-3a08-467c-af5c-25469a5848c0" width="45%" />
  <img src="https://github.com/user-attachments/assets/302e58cd-29e8-45fc-9a76-5cb67f71579b" width="45%" />
</p>
The results for a small scale model were about as I expected, combining all cubes into one mesh seems to be the most stable option by far, dropping off less than half as much per frame as it is when using GPU instancing, at the cost of memory. 

What did surprise me, was the fact that GPU Instancing actually starts off almost 20% higher, which I assume is because unity is marking space as used in preparation for matrices, materials and other data which it would need if a lot of objects are drawn. 

Another thing I took note of is that with a low amount of vertices per object like this  one, having a lot of individual objects actually has the chance to take over both GPU instancing and combining meshes in RAM usage. This is most likely caused by the fact that individual objects need memory for storing all of its components and object data, while the combined mesh only has to store that once. If the size of the object with its components is bigger than the mesh itself then it would make sense for the individual objects to take up more space per mesh.  

### Sphere, 500 Vertices
<p float="left">
  <img src="https://github.com/user-attachments/assets/28a7f33a-1eab-4b07-80b5-320d2576683d" width="45%" />
  <img src="https://github.com/user-attachments/assets/4d95d564-bddc-423e-9458-4a147357479f" width="45%" />
</p>
This is where things start to get interesting, when switching to a bigger model it becomes apparent that with more and more objects, the difference between GPU instancing and combining a mesh starts to fade away in terms of FPS. In terms of RAM usage however, that’s another story. With the smaller 24 vert model combining a mesh could increase FPS by almost 150%, and use a near identical amount of ram. Getting to the bigger model, after about five thousand objects there is no noticeable difference in FPS anymore between the GPU instanced objects and the combined mesh, however, the RAM usage shows an increase of about 200%.

While GPU Instancing has a nearly consistent amount of ram in use, creating a new mesh with all objects combined forces every object to be stored as its own mesh, instead of telling unity that it is the same mesh, just copy pasted. 

About the individual objects there is also something notable, because the FPS remains nearly the exact same as with the 24 vertices cube. This does really show that at a high object count the mesh itself barely influences the frame duration, and the fact that it has to call a separate draw call for each object is the real culprit. This is also why combining meshes or GPU Instancing techniques are so important, because it only has to make one draw call, instead of thousands. 

### Sphere, 15000 vertices
<p float="left">
  <img src="https://github.com/user-attachments/assets/ca133ecf-1901-48df-bf9f-38f26bffb8d5" width="45%" />
  <img src="https://github.com/user-attachments/assets/ec79f479-3ce8-42d0-bfbd-0420f97f7bc2" width="45%" />
</p>
Lastly I tested with a large fifteen thousand vertices model, Before the redo’s, during my first attempt I did the same, at that point it was because I was expecting unity to be able to handle it fine, it was only at that point that I learned the huge ram usage of combining meshes, which gave me the idea of also graphing the RAM usage. 

This test was mainly just for fun, I was completely aware that it would crash at some point, and it seems to happened right around 5 gigabytes of memory used. Apparently, Unity just assumes there to be a memory leak when an object takes up more than 5 gigabytes of memory, for combined meshes or individual objects this will never be the case, because creating a single mesh that takes up 5GB of space seems nearly impossible. 

Aside from that, its also worth quickly noting that at this point, using thousands of objects, all fifteen thousand vertices each, there is no noticeable difference in FPS anymore. I’m kind of surprised that unity even manages to push 25 FPS with five thousand objects, fifteen thousand vertices each, equating to about 75 million vertices in total. 

## Conclusion
I believe it is fair to say that it is worth investing a little time to combine some meshes, and  GPU instancing others. In low poly games this could more than double your fps count, in other scenarios it still can have a major effect on render times, although it will greatly depend on the quality of your assets.  Combining meshes should only be done with memory management in mind and while being more efficient at a small scale its advantage will completely disappear when more complex models come to play. 

