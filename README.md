# Vision-Guided-Robot-Manipulation
Vision-guided robotic manipulation using a Techman TM5 collaborative robot, integrating ML-based object detection, multimodal object recognition, coordinate transformations, ROS 2-based packing planning, and automated pick-and-place operations.
## Vision-Guided Candy Sorting with a TM5 Collaborative Robot

Built an automated pick-and-place system that sorts milk and lemon candies using a TM5 collaborative robot and its built-in camera.

- Trained a TM AI+ object detection model to distinguish milk candies from lemon candies. When multiple candies appeared in the camera view, the system selected the detection with the highest confidence score and checked whether its class still needed more pieces before picking it up. Target counts were configurable by class, such as seven milk candies and nine lemon candies.

- Designed a modular TMflow workflow that combined vision-based pick coordinates with robot-frame waypoints and voltage-based gripper control.

- Used the Techman Robot logo between two connected bins as a visual landmark. The robot located each bin opening relative to the landmark, allowing it to place candies into the correct bin even when the bin assembly was rotated.


### Experimental Demonstration
https://github.com/user-attachments/assets/7f9b3000-ce5c-4464-952e-bd925ff56dcd

## Gemini-Powered Object Recognition with OpenCV Foreground Extraction

Developed an object recognition pipeline that uses OpenCV to extract foreground objects from camera images and sends the extracted regions to a multimodal model through the Gemini API. The model returns semantic descriptions of the observed objects, enabling recognition across different object categories without training or fine-tuning a task-specific recognition model.

<img src="./keys.jpg" width="350" alt="Gemini recognition result for keys">



https://github.com/user-attachments/assets/156d9783-6666-46fa-be06-05ad4ee39daa



## Gemini-Assisted Vision-Guided Grasping with a TM5 Collaborative Robot

Extended the recognition pipeline to robotic grasping by combining Gemini-based object identification with vision-based object localization. A calibration board establishes the mapping between image coordinates and the robot-base coordinate frame, allowing the Techman TM5 collaborative robot to move to the identified object's location and execute a grasp.



https://github.com/user-attachments/assets/5507b8de-ec3a-4d60-ac83-a8b6a10d213a


## Vision-Guided Robotic Packing and Multi-Tray Planning with TM5 and ROS 2

Developed an automated robotic packing system that integrates eye-in-hand vision, digital I/O communication, ROS 2-based packing planning, and robotic manipulation.

- Used the TM5's built-in contour-based pattern matching to identify rectangular objects of different sizes on the workspace.

- Established digital I/O communication between the TM5 and an external computer, using dedicated high-level digital output signals to indicate the presence of corresponding objects.

- Developed a ROS 2 packing planner that uses predefined object dimensions to compute space-efficient arrangements, packing sequences, and placement orientations across single or multiple trays.

- Integrated vision-based localization, coordinate transformations, orientation compensation, and pneumatic suction control to execute the planned pick-and-place operations autonomously.

- The framework could be extended to automated parcel packing for industrial logistics by incorporating depth perception and online object dimension estimation.

### System Architecture

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    A["Eye-in-Hand Camera"]
    --> B["Contour-Based Pattern Matching"]
    --> C["Digital I/O Communication"]
    --> D["ROS 2 Object Identification and Dimension Lookup"]
    --> E["Single / Multi-Tray Packing Planner"]
    --> F["Packing Sequence and Placement Pose"]
    --> G["TM5 Robot Execution"]
    --> H["Pneumatic Suction and Object Placement"]
```

### Experimental Demonstration

#### Demo 1 — Vision-Guided Single-Tray Packing (5 Objects)

The TM5 identifies five rectangular objects and communicates their identities to the ROS 2 packing planner. The planner computes a space-efficient arrangement within a single tray, and the robot autonomously executes the corresponding packing sequence and placement orientations.



https://github.com/user-attachments/assets/5644ddfb-d876-4eb8-a6c2-9d296a6102a3



#### Demo 2 — Vision-Guided Multi-Tray Packing (7 Objects)

This scenario demonstrates automated packing with seven rectangular objects that require two trays. The ROS 2 planner distributes the objects across the trays and computes the corresponding packing sequences and placement orientations. After the first tray is cleared, the robot continues packing the remaining objects according to the second-tray arrangement, demonstrating sequential multi-tray execution.




https://github.com/user-attachments/assets/3bd92ee1-b702-4970-9234-a2522c4da4db


























