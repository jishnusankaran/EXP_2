# EXP-02 Image-Acquisition-using-Web-Camera

### DEVELOPED BY : JISHNUPRIYAN S
### REG NO : 212223240061

## AIM : 
Write the code to acquire and capture images using a web camera for digital image processing applications.

## SOFTWARE REQUIRED :
```
--> Anaconda - Python 3.7
--> Jupyter Notebook (for interactive development and execution)
```

## ALGORITHM :
### Step 1:
Start the program and import the required libraries (OpenCV, Matplotlib, time, and IPython.display).
### Step 2:
Initialize the webcam using cv2.VideoCapture(0) and capture image frames.
### Step 3:
Verify that each frame is captured successfully; otherwise, terminate the process.
### Step 4:
Save a captured frame as an image file and display it after converting it from BGR to RGB format.
### Step 5:
Process the captured frames by performing operations such as resizing and rotating.
### Step 6:
Display the processed frames continuously for visualization.
### Step 7:
Release the webcam resources and end the program.

## PROGRAM :

### Capture and Save a Single Webcam Image :
```py
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time

cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("captured_frame.jpg", frame)
cap.release()

captured_image = cv2.imread('captured_frame.jpg')

plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()
```

### Display Live Webcam Video Feed :
```py
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
```

### Display Resized Live Webcam Video Feed 
```py
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (100, 150))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()

```
### Display Rotated Live Webcam Video Feed 

```py
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()

```

1. 
<img width="611" height="346" alt="Screenshot 2026-08-20 131721" src="https://github.com/user-attachments/assets/421c5547-7866-4ad3-ac76-6b022c4e0bf4" />

2.
<img width="611" height="346" alt="Screenshot 2026-08-20 131721" src="https://github.com/user-attachments/assets/6d8be00a-f2e4-44a5-95db-4c29d726d913" />

3. 
<img width="299" height="454" alt="Screenshot 2026-08-20 131731" src="https://github.com/user-attachments/assets/23c5af09-922d-40c0-b63d-e37fd67c6196" />

4. 
<img width="249" height="449" alt="Screenshot 2026-08-20 131739" src="https://github.com/user-attachments/assets/4913f031-b128-40b0-bdd1-507eaeb8abf1" />

 ## RESULT :

The program captures and displays webcam images and live video while applying basic image processing operations such as resizing and    rotation in real time.
