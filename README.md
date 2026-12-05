# NYC Idling Detector 

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/felixstuart/NYC-Idling-Detector/blob/main/NYC_Idling_Detection.ipynb)

NYC law prohibits vehicles from idling for more than 3 minutes 
(1 minute near schools), with fines ranging from $350 to $2,000. 
This project uses publicly available traffic camera feeds to 
automatically detect potential violations by tracking stationary 
vehicles across frames.

## Pipeline 

Images are pulled from the official NYCTMC camera feeds, then fed into YOLOv8, which draws bounding boxes around vehicles. The bounding boxes are compared with those from future frames using intersection over union (IoU). The IoU values are fed into a Hungarian algorithm to find optimal pairings and determine how long cars have been idling. 

```mermaid
flowchart LR
    A[NYCTMC camera feeds] -->|frames| B[YOLOv8<br/>vehicle boxes]
    B --> C[IoU matrix<br/>frame t vs t+1]
    C --> D[Hungarian matching<br/>cost = 1 - IoU]
    D --> E[Track per vehicle<br/>stationary frames]
    E --> F{"Idle time over limit?"}
    F -->|yes| G[Flag violation]
```


## Demo

<img width="1212" height="831" alt="Screenshot 2026-05-03 at 12 45 44 PM" src="https://github.com/user-attachments/assets/b5339e9c-6598-49e4-94da-384ca618c351" />



## Setup

I ran the notebook on Google Colab with a T4 GPU to speed up YOLO inference time. 

## Data

This project uses NYCTMC traffic camera feeds. Contact NYC DOT 
at TMCDOT@dot.nyc.gov for their data-sharing agreement before 
collecting frames programmatically.
