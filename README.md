## EXPERIMENT 10 – OPENING AND CLOSING OPERATIONS
## Name: DHIVYASHREE R  
## Register Number:212225040077

## Aim

To implement Opening and Closing operations using Python and OpenCV.

## Software Required

1. Anaconda – Python 3.7
2. OpenCV
3. NumPy
4. Matplotlib
5. Jupyter Notebook

## Algorithm

**Step 1:** Import the necessary packages such as OpenCV, NumPy and Matplotlib.

**Step 2:** Create a blank image and add text to the image using `cv2.putText()`.

**Step 3:** Create a 3×3 structuring element (kernel) using NumPy.

**Step 4:** Perform the Opening operation using `cv2.MORPH_OPEN` and display the result.

**Step 5:** Perform the Closing operation using `cv2.MORPH_CLOSE` and display the result.

## Program


# Import the necessary packages
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

# Create a blank image
```
image = np.zeros((500, 500, 3), dtype=np.uint8)
```
# Create the Text using cv2.putText
```
font = cv2.FONT_HERSHEY_SIMPLEX

cv2.putText(image, 'DHIVYASHREE R',
            (100, 250), font, 1,
            (255, 255, 255), 2, cv2.LINE_AA)
```

# Create the structuring element
```
kernel = np.ones((3, 3), np.uint8)
```
# Display the input image
```
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')
plt.show()
```

# Use Opening operation
```
opened_image = cv2.morphologyEx(
    image, cv2.MORPH_OPEN, kernel)
```
# Display the result of Opening
```
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')
plt.show()
```
# Use Closing Operation
```
closed_image = cv2.morphologyEx(
    image, cv2.MORPH_CLOSE, kernel)
```

# Display the result of Closing
```
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis('off')
plt.show()
```

## Output

### 1. Display the Input Image

<img width="389" height="410" alt="image" src="https://github.com/user-attachments/assets/79282693-1450-41ec-ab82-9284e614fc74" />


### 2. Display the Result of Opening

<img width="389" height="410" alt="image" src="https://github.com/user-attachments/assets/f3a833c5-e355-4096-ab04-2cdca0f4fd36" />

### 3. Display the Result of Closing

<img width="389" height="410" alt="image" src="https://github.com/user-attachments/assets/2dc62a89-151d-4a72-86fa-7f4b7a0ff245" />

## Result

Thus, the Opening and Closing operations were successfully implemented on an image using Python and OpenCV.

