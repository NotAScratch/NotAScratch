<a href="https://github.com/NotAScratch/Autonomous-Mapping-and-Navigation">
  <img src="assets/aqua-abyss/banner.svg" width="100%" alt="Samir Sen: robotics, machine learning and embedded systems. An animated LiDAR scan sweeps a room." />
</a>

<p align="center">
  <a href="https://notascratch.github.io/Samir-Sen/"><img src="https://img.shields.io/badge/Portfolio-060c1a?style=for-the-badge&logo=googlechrome&logoColor=2fd8b0" alt="Portfolio" /></a>
  <a href="https://x.com/samirsen66"><img src="https://img.shields.io/badge/@samirsen66-060c1a?style=for-the-badge&logo=x&logoColor=white" alt="X / Twitter" /></a>
  <a href="https://github.com/NotAScratch?tab=followers"><img src="https://img.shields.io/github/followers/NotAScratch?style=for-the-badge&logo=github&label=Followers&labelColor=060c1a&color=f9b9cc" alt="GitHub followers" /></a>
</p>

<img src="assets/aqua-abyss/intro.svg" width="100%" alt="I build things that sense, decide and move. Right now that means a Jetson-powered robot that I'm teaching to map a room. I write the SLAM stack myself, starting from the raw LiDAR bytes, then benchmark it against the production tools. Alongside it runs a Gazebo digital twin, so the same code is tested in simulation before it touches the hardware. Every project here is written as an open research log." />

## Featured research

<p align="center">
  <a href="https://github.com/NotAScratch/Autonomous-Mapping-and-Navigation"><img src="assets/aqua-abyss/card-slam.svg" width="49%" alt="Autonomous Mapping and Navigation: SLAM from scratch on a real wheeled robot" /></a>
  <a href="https://github.com/NotAScratch/rosmaster-r2-sim"><img src="assets/aqua-abyss/card-sim.svg" width="49%" alt="Rosmaster R2 Sim: Gazebo digital twin with 16/16 parity checks passing" /></a>
  <a href="https://github.com/NotAScratch/Monkey-Deterrence"><img src="assets/aqua-abyss/card-bandar.svg" width="49%" alt="Bandar Sentinel: edge-AI monkey detection and non-lethal deterrence" /></a>
  <a href="https://github.com/NotAScratch/AQI-Monitor"><img src="assets/aqua-abyss/card-aqi.svg" width="49%" alt="AQI Monitor: ESP32 PM2.5 monitor streaming to ThingsBoard" /></a>
</p>

## Lab status

<img src="assets/aqua-abyss/lab-status-v2.svg" width="100%" alt="Lab status. Real robot: setup done, working on hardware, phase 1 of 12. Simulation twin: survey, model, drive, sensors, parity and room world done; SLAM and Nav2 are current. AQI Monitor: sensor, telemetry and LED panel done; calibration is current. Bandar Sentinel: survey done; the detection approach is current." />

### Up next

**Real robot**
- [ ] Publish my own LiDAR decoder's scans as a ROS 2 `LaserScan` node
- [ ] Mask the angles where the LiDAR sees the robot's own body
- [ ] Send wheel commands over serial with my own code

**Sim twin**
- [ ] Run `slam_toolbox` and Nav2 in simulation, then the same launch files on the robot
- [ ] Measure the real steering speed and IMU noise to replace the estimates
- [ ] Settle on one absolute yaw source for the EKF

**AQI Monitor**
- [ ] Calibrate the dust sensor's clean-air baseline

**Bandar Sentinel**
- [ ] Choose the detection and behaviour-classification approach
- [ ] Settle the architecture, hardware and site requirements
- [ ] Complete the regulatory and animal-welfare review
- [ ] Collect a local dataset and build the first prototype

**Further out:** odometry, mapping and SLAM written from scratch, a benchmark against `slam_toolbox` and `cartographer`, then localization, path planning, autonomous exploration and visual SLAM.

<details>
<summary><b>Recent findings</b></summary>
<br />

- **Don't trust device names.** `/dev/rplidar` and `RPLIDAR_TYPE` pointed to a Slamtec RPLidar. Tracing the vendor launch files showed the sensor is actually a **YDLIDAR 4ROS** at 512000 baud. I now decode its packet protocol with my own code.
- **The LiDAR's zero isn't the robot's front.** Straight ahead is at about 303° in the sensor's own angles, and they increase clockwise, the opposite of ROS.
- **The twin now has a real room.** `office_room` copies the 5 × 3 m room the robot is moving to, with a script that checks the simulated LiDAR against it.
- **The real EKF runs unchanged in simulation.** It matches within 0.9% on distance and 2.8% on turning.
- **A bug the twin surfaced:** the robot's shipped EKF config fuses two absolute yaw sources, which makes `/odom` zig-zag.

</details>

## More from the lab

<p>
<a href="https://github.com/NotAScratch/FYP_Object_detection"><img src="assets/aqua-abyss/row-fyp.svg" width="100%" alt="FYP_Object_detection: SSD MobileNet V3 object detection with a Python API and Spring Boot web app" /></a>
<a href="https://github.com/NotAScratch/Real-Time-Object-Detection-and-Distance-Measurement-with-Computer-Vision"><img src="assets/aqua-abyss/row-distance.svg" width="100%" alt="Real-Time Object Detection and Distance: detects objects in live video and estimates their distance" /></a>
<a href="https://github.com/NotAScratch/Neural-Networks"><img src="assets/aqua-abyss/row-nn.svg" width="100%" alt="Neural-Networks: LSTM and TensorFlow/Keras experiments" /></a>
<a href="https://github.com/NotAScratch/Natural-Language-Processing"><img src="assets/aqua-abyss/row-nlp.svg" width="100%" alt="Natural-Language-Processing: sentiment analysis, word clouds and ensemble learning" /></a>
<a href="https://github.com/NotAScratch/AI"><img src="assets/aqua-abyss/row-ai.svg" width="100%" alt="AI: BFS vs DFS, KNN, SVM and disease prediction" /></a>
<a href="https://github.com/NotAScratch/Weather-Prediction"><img src="assets/aqua-abyss/row-weather.svg" width="100%" alt="Weather-Prediction: end-to-end regression on weather data" /></a>
<a href="https://github.com/NotAScratch/House-Price-Prediction"><img src="assets/aqua-abyss/row-house.svg" width="100%" alt="House-Price-Prediction: predicts house prices from location, size and amenities" /></a>
<a href="https://github.com/NotAScratch/Learning-Pyspark"><img src="assets/aqua-abyss/row-spark.svg" width="100%" alt="Learning-Pyspark: distributed data processing with Spark" /></a>
<a href="https://github.com/NotAScratch/ESP-32-DHT-11-gsm-module-live-humidity-and-temprature-monitoring"><img src="assets/aqua-abyss/row-esp32.svg" width="100%" alt="ESP-32 Climate Monitor: live temperature and humidity over cloud and GSM" /></a>
<a href="https://github.com/NotAScratch/Arduino-BT-CAR"><img src="assets/aqua-abyss/row-btcar.svg" width="100%" alt="Arduino-BT-CAR: a Bluetooth-controlled rover" /></a>
</p>

## Also in the works

<img src="assets/aqua-abyss/works.svg" width="100%" alt="Private or early-stage projects: a second robot platform, retail robotics, vision-based tracking, agri-tech, a property platform, an offline-first mobile app for exam preparation, and a job-matching platform." />

## Toolbox

<img src="assets/aqua-abyss/toolbox.svg" width="100%" alt="Toolbox. Robotics: ROS 2, Gazebo, NVIDIA Jetson, SLAM, EKF, Nav2. AI/ML: PyTorch, TensorFlow, OpenCV, scikit-learn, Spark, Jupyter. Embedded: ESP32, Arduino, PlatformIO, MQTT. Languages and backend: Python, C++, Java, TypeScript, Spring Boot, Linux." />

---

<p align="center">
  <sub>Off the keyboard: ♟️ chess · 🃏 poker · 🎣 fishing · ⚽ football</sub><br />
  <sub><i>Curious by default. Building to find out.</i></sub>
</p>
