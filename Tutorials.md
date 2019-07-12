# There are three ways to launch GeoSparkSim application, interface, commands, and manuscript.

### Interface
`java -cp target/GeoSparkSim-1.0-SNAPSHOT-jar-with-dependencies.jar com.zishanfu.geosparksim.GeoSparkSim -o`
<p align="center"><img src="https://github.com/zishanfu/GeoSparkSim/blob/dev/docs/images/ui.png" width="700"></p>

* Select an area 
  1. Drag the red box to locate an area.
  2. Use the mouse to zoom in/out.
  3. Drag the top-left or bottom-right red square to change red box shape.
* Enter the number of vehicles in simulation.
* Enter the simulation steps.
* Enter the time per steps(second). For example, 600 steps and 1 second per steps means 10 minutes simulation.
* Select the vehicle generation method in the dropdown list, Data-space oriented approach(DSO) or Network-based approach(NB). Data generation Reference[link](https://link.springer.com/article/10.1023/A:1015231126594).
* Enter the output path to save the results.
* Click run simulation to start.
* The text area will keep track of the simulation process.
* When the simulation finished, click on show visualization and it will open traffic visualization panel.
<p align="center"><img src="https://github.com/zishanfu/GeoSparkSim/blob/dev/docs/images/traffic.png" width="700"></p>

### Commands
GeoSparkSim provides option fields with scripts that user can launch simulation by demand. [Commands](https://github.com/zishanfu/GeoSparkSim/wiki/Commands)
The script is an example to simulate 10000 vehicles, 600 steps, 1 second per steps with 10 partition and do repartition in every 60 steps.

`java -cp target/GeoSparkSim-1.0-SNAPSHOT-jar-with-depenies.jar com.zishanfu.geosparksim.GeoSparkSim -c -d -n 10000 -p 10 -r 60 -s 600 -t 1 -f /your/results/path/`

### Manuscript
GeoSparkSim provides manuscript option to define simulation parameters and launch application.

# Development
Download Eclipse or Intellij IDE and install Java and Scala packages.
Download GeoSparkSim and import it as a Maven project.

### Eclipse
Click on run as Maven build. Enter clean install to build the application. Click on run as Run Configurations and enter `-o` in program arguments to get start with GeoSparkSim user interface.

### IntelliJ
Build the project and click on run configurations. Enter main class entry **com.zishanfu.geosparksim.GeoSparkSim** with `-o` argument to get start.
