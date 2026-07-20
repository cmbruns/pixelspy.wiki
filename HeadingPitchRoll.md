## Coordinate Reference Frames

| Frame         | Up direction   | Forward direction | Right direction       |
|-------------- | ------------   | ----------------- | ---------------       |
| Real World    |  sky           | north             |  east                 |
| Camera        |  top of camera | front lens        |  right side of camera |
| Uncorrected Image | image top  | image center      |  image right          |
| Viewer App |  top of screen    | user eye -> screen center |  screen right         |
| Corrected Image |  image top   | image center      |  image right          |

## GPano camera pose angles

| Frame  | Zero heading,pitch,roll | Positive camera heading (yaw)<br>GPano:PoseHeadingDegrees | Positive camera pitch<br>GPano:PosePitchDegrees | Positive camera roll<br>GPano:PoseRollDegrees |
| ------ | ----------------------- | ----------------------- | --------------------- | -------------------- |
| Real World | forward north<br>right east | forward north<br>right east | forward north<br>right east | forward north<br>right east |
| Aviation analogy | nose north<br>wings level | nose east of north<br>wings level | nose tilted up<br>horizon level | nose north<br>right wing dipped down<br><img width="120" alt="aviation_plus_roll" src="https://github.com/user-attachments/assets/91a06162-2205-4edc-a5e4-89aab5bd555a" /> | 
| Camera | lens points north<br>camera level | lens points east of north<br>camera level | lens points above horizon<br> | right side dipped down |
| Uncorrected image | north at center<br>horizon level<br><img width="120" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north left of center, horizon level | horizon below center, horizon level | horizon rotated ccw |
| Viewer correction | none | move horizon right | move horizon up | rotate horizon cw |
| Corrected image | north at center<br>horizon level<br><img width="120" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="120" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="120" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="120" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |
