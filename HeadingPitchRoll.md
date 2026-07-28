# Handling GPano Heading, Pitch, and Roll values.

When reasoning about spatial transformations, it can be helpful to individually reason about each distinct coordinate reference frame. There are at least five frames relevant to understanding the GPano:Pose values.

## Coordinate Reference Frames

| Coordinate Frame | Up direction   | Forward direction | Right direction       |
|-------------- | ------------   | ----------------- | ---------------       |
| Real World    |  sky           | north             |  east                 |
| Camera        |  top of camera | front lens        |  right side of camera |
| Uncorrected Image | image top  | image center      |  image right          |
| Viewer App |  top of screen    | user eye -> screen center |  screen right         |
| Corrected Image |  image top   | image center      |  image right          |

## GPano camera pose angles

The three pose angles *GPano:PoseHeadingDegrees*, *GPano:PosePitchDegrees*, and *GPano:PoseRollDegrees* describe the orientation of the camera used to capture panoramic 360 image. In particular they represent the pose of the *camera frame* as it relates to the *world frame*. These three rotation values heading, pitch, and roll are directly related to the same concepts used in aviation and aerospace, where the heading (yaw), pitch, and roll describe the orientation of an aircraft in the world. These angles have the same meaning in both the aerospace and photography fields.

| Camera (Ricoh Theta) | Aircraft |
| --- | --- |
| <img src="https://raw.githubusercontent.com/ricohapi/theta-api-specs/main/theta-metadata/assets/img/axis.png" width="200"> | <img alt="Roll-Pitch-and-Yaw-Positive-Rotation-Angles-in-the-Aircraft-Frame" src="https://github.com/user-attachments/assets/e1a13325-2096-4b0d-9524-554f47cd713d" width="300"/> |


| Coordinate Frame  | Zero heading,pitch,roll | Positive camera heading (yaw)<br>GPano:PoseHeadingDegrees | Positive camera pitch<br>GPano:PosePitchDegrees | Positive camera roll<br>GPano:PoseRollDegrees |
| ------ | ----------------------- | ----------------------- | --------------------- | -------------------- |
| Real World (never changes) | forward north<br>right east<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | forward north<br>right east<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | forward north<br>right east<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | forward north<br>right east<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |
| Aviation analogy | nose north<br>wings level | nose east of north<br>wings level | nose tilted up<br>horizon level | nose north<br>right wing dipped down<br><img width="130" alt="aviation_plus_roll" src="https://github.com/user-attachments/assets/91a06162-2205-4edc-a5e4-89aab5bd555a" /> | 
| Camera | lens points north<br>camera level | lens points east of north<br>camera level | lens points above horizon<br> | right side dipped down |
| Uncorrected image | north at center<br>horizon level<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north left of center, horizon level | horizon below center, horizon level | horizon rotated ccw<br><img width="130" alt="RollHorizon" src="https://github.com/user-attachments/assets/b255eee9-923c-4595-bc50-8aa683329c24" /> |
| Viewer correction | none | move horizon right | move horizon up | rotate horizon cw<br><img width="130" alt="RollHorizonCorrection" src="https://github.com/user-attachments/assets/ffdf9d76-81e0-46c9-9063-8ff449ff938a" /> |
| Corrected image | north at center<br>horizon level<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="130" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |


| Coordinate Frame  | Zero camera roll | Positive camera roll<br>GPano:PoseRollDegrees |
| ------ | ----------------------- | ----------------------- |
| Real World (never changes) | forward north<br>right east<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | forward north<br>right east<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |
| Aviation analogy | nose north<br>wings level | nose north<br>right wing dipped down<br><img width="250" alt="aviation_plus_roll" src="https://github.com/user-attachments/assets/91a06162-2205-4edc-a5e4-89aab5bd555a" /> | 
| Camera | lens points north<br>camera level<br><img width="250" alt="IMG_1482_cropped" src="https://github.com/user-attachments/assets/1e58f548-c8a8-4c67-9aa7-c2ad1fb5d79d" /> | right side dipped down<br><img width="250" alt="IMG_1484_cropped2" src="https://github.com/user-attachments/assets/dafa550c-0fe4-44b8-820a-373b606b03d5" /> |
| Uncorrected image | north at center<br>horizon level<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | horizon rotated ccw<br><img width="250" alt="RollHorizon" src="https://github.com/user-attachments/assets/b255eee9-923c-4595-bc50-8aa683329c24" /> |
| Viewer correction | none | rotate horizon cw<br><img width="250" alt="RollHorizonCorrection" src="https://github.com/user-attachments/assets/ffdf9d76-81e0-46c9-9063-8ff449ff938a" /> |
| Corrected image | north at center<br>horizon level<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |

