# About GPano Pose Roll values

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

NOTE: The red arrow showing camera yaw angle (above) from the Ricoh Metadata documentation actually points in the opposite direction to how it really works. Pitch and roll are correct.

## Positive PoseRollDegrees value scenario

The following table shows the meaning of the camera pose roll angle in each of the reference frames, including some photos I took to demonstrate how it works in the popular Ricoh Theta series of cameras.

The GPano angle metadata are created by the camera itself. This line of cameras has been in popular use for more than ten years.

| Coordinate Frame  | Zero camera roll | Positive camera roll<br>GPano:PoseRollDegrees |
| ------ | ----------------------- | ----------------------- |
| Real World<br>(never changes) | forward north<br>right east<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | forward north<br>right east<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |
| Aviation analogy | nose north<br>wings level<br><img width="250" alt="aviation_level" src="https://github.com/user-attachments/assets/44f48730-f720-45f8-b6f7-d8aa868ba146" /> /> | nose north<br>right wing dipped down<br><img width="250" alt="aviation_plus_roll" src="https://github.com/user-attachments/assets/91a06162-2205-4edc-a5e4-89aab5bd555a" /> | 
| Camera<br>My Ricoh Theta S | lens points north<br>camera level<br><img width="250" alt="IMG_1482_cropped" src="https://github.com/user-attachments/assets/1e58f548-c8a8-4c67-9aa7-c2ad1fb5d79d" /> | right side dipped down<br><img width="250" alt="IMG_1484_cropped2" src="https://github.com/user-attachments/assets/dafa550c-0fe4-44b8-820a-373b606b03d5" /> |
| Uncorrected image<br>(schematic) | north at center<br>horizon level<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | horizon rotated ccw<br><img width="250" alt="RollHorizon" src="https://github.com/user-attachments/assets/b255eee9-923c-4595-bc50-8aa683329c24" /> |
| Uncorrected image<br>(cropped) | <img width="250" alt="R0017284_cropped" src="https://github.com/user-attachments/assets/a43a6420-cb88-49d3-ab81-f59bf706fce5" /> | <img width="250" alt="R0017286_cropped" src="https://github.com/user-attachments/assets/ea1456e7-f34c-4819-b14f-d612a471661e" /> |
| GPano:PoseRollDegrees<br>(from the camera itself) | -0.7 degrees | +10.1 degrees |
| Viewer correction | (negligible) | rotate horizon cw<br><img width="250" alt="RollHorizonCorrection" src="https://github.com/user-attachments/assets/ffdf9d76-81e0-46c9-9063-8ff449ff938a" /> |
| Corrected image<br>(schematic) | north at center<br>horizon level<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> | north at center<br>horizon level<br><img width="250" alt="oriented_image" src="https://github.com/user-attachments/assets/47e592d0-9ad0-45db-a234-c1b55c2a6eaf"/> |
| Corrected image<br>(vimage viewer) | <img width="250" alt="R0017284_view" src="https://github.com/user-attachments/assets/3b52f1de-fadf-42e5-93a6-f93e8d76dc24" /> | <img width="250" alt="R0017286_view" src="https://github.com/user-attachments/assets/e017cb19-b85c-4095-a9f3-3c7ba2adf74e" /> |

## Comparison of pose roll correction in panorama viewers

I loaded the same +10.1 degree PoseRollDegrees image from the table above in several panorama viewers. Remember this input image is taken directly from the camera without modification. It is a raw unmodified camera image.

| Viewer | Result | Verdict |
| ------ | ------ | ------- |
| [360PanoMeta](https://tools.rodrigopolo.com/360PanoMeta/) | <img width="250" alt="360PanoMeta_new" src="https://github.com/user-attachments/assets/7b8d1b62-8da2-4aa1-8514-e81dc528239e" /> | PASS<br>~~FAIL~~ |
| [360PhotoCam](https://360photocam.com/online-viewer/) | <img width="250" alt="360PhotoCam" src="https://github.com/user-attachments/assets/ec7027bd-0e6b-435e-93a7-1b1ec0a69c61" />| PASS |
| [PanoramaGenerator](https://panoramagenerator.com/360-panorama-viewer) | <img width="250" alt="PanoramaGenerator" src="https://github.com/user-attachments/assets/13608c31-492b-4f7d-835a-2c65e3d89e18" /> | PASS |
| [PhotosphereViewer](https://photo-sphere-viewer.js.org/playground.html) | <img width="250" alt="photo-sphere-viewer_new" src="https://github.com/user-attachments/assets/3d887732-82dd-4b13-8a35-a1fb70d3fad8" /> | PASS<br>~~FAIL~~ |
| [renderstuff](https://renderstuff.com/tools/360-panorama-web-viewer/) | <img width="250" alt="renderstuff" src="https://github.com/user-attachments/assets/e516bd8f-5ef5-4330-82ea-e64f5b8a4490" /> | PASS |
| [vimage](https://github.com/cmbruns/vimage) | <img width="250" alt="R0017286_view" src="https://github.com/user-attachments/assets/e017cb19-b85c-4095-a9f3-3c7ba2adf74e" />| PASS |
| [FSPViewer](https://www.fsoft.it/FSPViewer/download/) | <img width="250" alt="fspviewer" src="https://github.com/user-attachments/assets/b58a2b0d-64d1-43fb-af12-3667d0c5eaec" /> | FAIL<br>(metadata ignored) |
| [Html360](https://progamergov.github.io/html-360-viewer/) | <img width="250" alt="Html360" src="https://github.com/user-attachments/assets/84979e37-faa8-420d-a165-13e4b29d17ea" /> | FAIL<br>(metadata ignored) |
| [Pannelum](https://pannellum.org/documentation/overview/tutorial/) | <img width="250" alt="pannelum" src="https://github.com/user-attachments/assets/a1574c08-2c1b-47d9-ad08-2551ce9ab3d9" /> | FAIL<br>(metadata ignored) |
| [Panoee](https://panoee.live/) | <img width="250" alt="image" src="https://github.com/user-attachments/assets/c5043ae2-81ff-47eb-8b30-3be7bbbcb027" /> | FAIL<br>(metadata ignored) |
| [Panoraven](https://panoraven.com/en/share-360-photo) | <img width="250" alt="panoraven" src="https://github.com/user-attachments/assets/2911a935-bde0-4101-90e2-3c3a30364341" /> | FAIL<br>(metadata ignored) |
| [SimplePanoramaViewer](https://apps.microsoft.com/detail/9ppd1bz9pkbj?hl=en-US&gl=US) | <img width="250" alt="SimplePanoramaViewer" src="https://github.com/user-attachments/assets/ba82a1ad-4dae-420e-bb6d-d67e6ed66e97" /> | FAIL<br>(metadata ignored) |
