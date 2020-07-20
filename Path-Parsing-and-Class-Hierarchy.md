# Class Hierarchy
![image](https://user-images.githubusercontent.com/37567672/87974719-7bdad480-ca98-11ea-9839-0437e2891f35.png)
The different sections show the different domains. The Class path uses an aggregation ownership over the other domains. When we think of a path, we are really talking about a few different sections of data: 
1. The actual data that tells us where the path is located in coordinates
2. The style of the path. This tells us about things like fill, color etc.
3. Any transforms applied to the path. This doesn't seem to happen very often, as the path coordinates just change, but it is technically allowed so I figured that it is important to have this here.

# Path Parsing
This is a general idea of what using the path class might look like in conjunction with the SVG Parse class. 
![image](https://user-images.githubusercontent.com/37567672/87733132-df18ee00-c79c-11ea-9ecb-d9ab805e1b3d.png)
I wrote the interfaces between the two classes separately by what actually made sense, so I was testing here to see if they were practical. This is to let us work on things separately and decouple them completely.
Lets now take a peak inside of Path.lvclass:Initialize.vi which very closely resembles the sudo UML diagram from above:
![image](https://user-images.githubusercontent.com/37567672/87974809-a0cf4780-ca98-11ea-91ae-c95c8f09b118.png)
This is using a factory pattern to create the different commands for both the Paths and Transforms. I did these in parallel because they can both take a few milliseconds, so I figured that since they have no dependencies, I might as well do them in parallel to try and speed up the process.

## Path Commands
Each command is slightly different when it comes to the number of expected coordinates, and needed points to make the command have meaning. By this I mean that a Lineto command needs the point before it, and the closepath command needs both the initial point and the point before it. Furthermore, the lineto command takes a single point, while the curveto command takes 3, the Horizontal and Vertical lineto commands only take 1 coordinate, rather than a point (ie 2 coordinates). And to complicate things even further, the closepath command takes zero points.
