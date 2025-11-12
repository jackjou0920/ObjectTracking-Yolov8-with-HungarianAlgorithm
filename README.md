# ObjectTracking-Yolov8-with-HungarianAlgorithm

## Objective
Implement visual multiple object tracking on videos using Detection model and Hungarian algorithm, and calculate the total number of people appearing in the video.

## Steps and Rules
1. Choose Yolov8 as the detection model and do detection for each frame
    - It is only necessary to detect the **people** category
2. Using Hungarian algorithm to match the bounding boxes
    - Decide on the cost factor including GIOU, central distance, ReID similarity, etc.
    - If same person leaves and re-enters the frame, they should be counted as a different individual
3. Calculate the total number of people in the video
    - People count on the upper left corner
4. Render tracking results and save the video
    - Box of different instance should be colored with difference colors
    - Box of the same instance should maintain the same color within frames
    - Visualize each people’s trajectory

## Results
[![Watch the video](https://img.youtube.com/vi/OWZ6AqwoZrw/maxresdefault.jpg)](https://youtu.be/OWZ6AqwoZrw)

### [Watch this video on YouTube](https://youtu.be/OWZ6AqwoZrw)
