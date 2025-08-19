

Welcome to the Team02-Course wiki! Autonomous Vehicle Platform.

This repository contains the complete software stack for our autonomous vehicle platform, organized into specialized submodules.
Our autonomous vehicle platform integrates multiple computing systems, sensors, and machine learning models to provide a comprehensive solution for autonomous driving research and development.

## Documentation Pages

- [**Components**](https://github.com/SEAME-pt/Team02-Course/wiki/Components) – Overview of all software modules.
- [**Features**](https://github.com/SEAME-pt/Team02-Course/wiki/Features) – Core capabilities and functionalities of the system:
  - [🔁 Adaptive Cruise Control (ACC)](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-adaptive-cruise-control-acc)  
  - [🛣️ Lane Keeping Assist System (LKAS)](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-lane-keeping-assist-system-lkas)  
  - [🚶 Crosswalk Speed Reduction](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-crosswalk-speed-reduction)  
  - [🛑 Stop Sign Detection](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-stop-sign-detection)  
  - [🚦 Traffic Light Handling](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-traffic-light-handling)  
  - [🚧 Obstacle Avoidance](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-obstacle-avoidance)  
  - [🆘 Emergency Braking](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-emergency-braking)  
  - [⛔ Trajectory Feasibility Check](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-trajectory-feasibility-check)  
  - [🔒 Safety Conditions](https://github.com/SEAME-pt/Team02-Course/wiki/Features#-safety-conditions)   


## Submodule Documentation Pages

| Submodule                                                                 | Description                                                                 |
|---------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [**JetsonNano**](https://github.com/SEAME-pt/Team02-JetsonNano/wiki)      | Main vehicle control software, sensor integration, and autonomous capabilities. |
| [**RaspberryPi**](https://github.com/SEAME-pt/Team02-RaspberryPi/wiki)    | Instrument cluster and user interface.                                      |
| [**MicroController**](https://github.com/SEAME-pt/Team02-MicroControllers/wiki) | Arduino-based control for sensors and actuators.                            |
| [**MachineLearning**](https://github.com/SEAME-pt/Team02-MachineLearning/wiki) | Lane detection, object recognition, and perception algorithms.              |
| [**Dataset**](https://github.com/SEAME-pt/Team02-Dataset/wiki)            | Tools for dataset creation, preprocessing, and management.                  |
| [**ADAS_SIL**](https://github.com/SEAME-pt/Team02-ADAS_SIL/wiki)          | Software-in-the-Loop testing with CARLA simulator.                          |
| [**Libs**](https://github.com/SEAME-pt/Team02-Libs/wiki)                  | Shared libraries and utility functions.                                     |

---


## Repo Structure

```
Team02-Course/
├── JetsonNano/         # Main vehicle control software
├── RaspberryPi/        # Instrument cluster and UI
├── MicroController/    # Arduino code for sensors/actuators
├── MachineLearning/    # ML models for perception
├── Dataset/            # Dataset management and generation
├── ADAS_SIL/           # A Software-in-the-Loop (SIL) testing environment
└── Libs/               # Dataset management and generation
```

