# 2025 trip: September to October

In September and October 2025 I was at Universiti Malaysia Perlis (UniMAP) in Malaysia on the UniMAP SRIT Mobility Program, which ran under the course 20IT801 Internship. I came from Sri Ramakrishna Institute of Technology (SRIT), Coimbatore. The sessions covered IoT with the Raspberry Pi Pico W, ROS (Robot Operating System) and machine learning. This folder holds the reports and slides from the three projects I worked on there.

## Projects

### 1. ROS mobile robot: design, SLAM and localization

Folder: [`ros-robot-design-and-slam/`](ros-robot-design-and-slam/)

This is our report for the ROS workshop run by UniMAP's Faculty of Electrical Engineering & Technology. The instructors were Assoc. Prof. Dr. Kamarulzaman Kamarudin and Dr. Nurul Izzati Mohd Saleh.

- **Part 1, ROS basics.** We worked with ROS Noetic on an Ubuntu virtual machine. We drove one turtle in turtlesim in a zig-zag using keyboard teleop, and a mimic node made a second turtle copy every move. This used topic remapping and a launch file. We then used rqt_graph to show how the nodes and topics connect.
- **Part 2, robot design and SLAM.** We described our own mobile robot (chassis, wheels and joints) in URDF/xacro, checked it in RViz with joint_state_publisher_gui, spawned it in Gazebo and drove it with teleop_twist_keyboard. We then mapped the environment with slam_toolbox and saved the map as .pgm and .yaml with map_server. Next we localized the robot on the saved map with AMCL and compared exploring at different speeds. The report's conclusion is that controlled movement gives a more accurate map.

Team (Group 7): Vignesh V, Madhumitha G S

Files:
- `ros-course-project-report.pdf`: the report (14 pages, with screenshots from turtlesim, rqt_graph, RViz and Gazebo). I removed our student ID numbers from the cover page.

### 2. Air Orchestra: gesture-controlled music on a Raspberry Pi Pico W

Folder: [`air-orchestra/`](air-orchestra/)

Air Orchestra is an IoT music system for beginners. You play notes by moving your hand in the air, without needing an instrument that is costly or easy to break.

- Ultrasonic sensors read hand gestures and map them to seven musical notes, which a buzzer plays.
- A side ultrasonic sensor switches between piano, guitar and flute modes.
- LEDs light up with each note, so you can see what you played.
- A light sensor (LDR) turns the system on only when the room is lit.
- Note and instrument data are sent live to an Adafruit IO dashboard.

The report lists three next steps: more instruments, a mobile app and machine learning for better gesture detection. Page 3 has photos of the breadboard build, the Adafruit IO dashboard and the CircuitPython code open in the Thonny editor.

Team: Vignesh V, Madhumitha G S, Kshamya Reddy S K (report dated 24 September 2025)

Files:
- `air-orchestra-report.pdf`: the project report (3 pages).

### 3. Water quality classification with a neural network

Folder: [`water-quality-classification/`](water-quality-classification/)

A neural network that sorts water samples into three classes (potable, moderately polluted, highly polluted) from three readings: electrical conductivity (EC, ms/cm), pH and total dissolved solids (TDS, ppm).

- **Data:** 3,600 samples per class. There were no missing values. Labels were one-hot encoded and the data was split 80% for training and 20% for testing.
- **Exploration:** Histograms and D'Agostino's K-squared test showed the features are not normally distributed, so Spearman correlation was used. EC and TDS had the highest correlation (0.89).
- **Model:** a dense network with 3 inputs, hidden layers of 500 (ReLU), 100 (sigmoid) and 50 (sigmoid) neurons, and a 3-neuron softmax output. Trained with Adam and categorical cross-entropy for 150 epochs, batch size 100.
- **Result:** 99.46% training accuracy and 99.26% validation accuracy. The slides include the accuracy and loss curves.

Team: the slides credit "Team 1". Presented 2 October 2025.

Files:
- `water-quality-classification-slides.pdf`: the presentation (11 slides), exported to PDF from the final PowerPoint version.

The dataset (EC, pH and TDS readings, 10,800 rows) is not included because I couldn't confirm its source or licence.

## About these files

Only the reports and slides were kept. The ROS work ran inside an Ubuntu virtual machine whose disk is no longer on my laptop, and the other code didn't survive either, so there is nothing here to run.
