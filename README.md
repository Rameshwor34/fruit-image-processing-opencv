# Fruit Image Processing with OpenCV

[**Open website**](https://rameshwor34.github.io/fruit-image-processing-opencv/)

A comprehensive image processing project using **Python, OpenCV, NumPy, and Matplotlib** for automated fruit analysis, segmentation, morphology, edge detection, and shape-based feature detection.

## Overview

This project explores fundamental and practical **digital image processing and computer vision techniques** through fruit images and synthetic test images. The work progresses from basic image representation and color segmentation to morphological mask cleanup, edge detection, corner detection, circle detection, and a complete end-to-end fruit localization pipeline.

The main objective is to understand not only how to apply OpenCV operations, but also **why each operation works, what mathematical principle it follows, and how changing its parameters affects the resulting image**.

## Technologies Used

* **Python**
* **OpenCV**
* **NumPy**
* **Matplotlib**
* **Jupyter Notebook**

## Topics Covered

### Part A — Color Segmentation

* BGR and RGB image representations
* HSV color space
* HSV thresholding
* Fruit color masking
* Binary segmentation
* Comparison of different HSV thresholds

### Part B — Image Processing

* Image loading and visualization
* Grayscale conversion
* Color-space transformations
* Pixel-level image analysis

### Part C — Morphology & Mask Cleanup

Morphological operations were applied to binary fruit masks to remove noise and repair segmentation defects.

The project demonstrates:

* **Erosion**
* **Dilation**
* **Opening**
* **Closing**
* **Morphological Gradient**
* **Top Hat**
* **Black Hat**

The morphological gradient is defined as:

$$
\text{Gradient} = \text{Dilation} - \text{Erosion}
$$

Top Hat transformation is:

$$
\text{Top Hat} = \text{Original} - \text{Opening}
$$

and Black Hat transformation is:

$$
\text{Black Hat} = \text{Closing} - \text{Original}
$$

A synthetic `j`-shaped morphology image was also used to demonstrate how morphological operations affect structures of different thicknesses. The **Top Hat transform** was observed to isolate thin bright strokes and small bright structures removed during opening.

### Part D — Shape & Feature Detection

The project implements several classical feature and shape detection techniques.

#### Canny Edge Detection

Canny edge detection was applied using different threshold pairs and its complete processing pipeline was studied:

1. Gaussian smoothing
2. Gradient magnitude and direction
3. Non-Maximum Suppression
4. Double thresholding
5. Hysteresis edge tracking

Both `cv2.Canny()` and a custom `CannyEdgeDetector` implementation were compared.

#### Harris Corner Detection

`cv2.cornerHarris()` was applied to a chessboard image to detect corner points. Different response thresholds were tested to observe how increasing the threshold produces smaller and more selective corner regions.

#### Hough Circle Transform

`cv2.HoughCircles()` was used to detect round fruits in a mixed-fruit bowl.

The parameters included:

```text
minRadius = 30
maxRadius = 100
```

After tuning the accumulator threshold:

```text
param2 = 50
```

the detector identified **8 round fruits**, while **9** were actually visible. The missed fruit was partially occluded, resulting in an incomplete circular boundary and insufficient votes in the Hough accumulator.

A circle is represented mathematically as:

$$
(x-a)^2+(y-b)^2=r^2
$$

where \((a,b)\) represents the center and \(r\) represents the radius.

### Part D Final Pipeline

The final deliverable combines several techniques into a single practical workflow:

$$
\boxed{
\text{Load}
\rightarrow
\text{BGR}\rightarrow\text{RGB}
\rightarrow
\text{HSV Mask}
\rightarrow
\text{Morphological Cleanup}
\rightarrow
\text{Canny Edges}
\rightarrow
\text{Bounding Box}
\rightarrow
\text{Save}
}
$$

This demonstrates how individual image-processing techniques can work together to transform a raw image into a **segmented, cleaned, bounded, and measurable object representation**.

## Project Structure

```text
fruit-image-processing-opencv/
│
├── fruit_image_processing.ipynb
├── README.md
├── .gitignore
│
├── images/
│   ├── banana.jpg
│   ├── chessboard.png
│   ├── green_apple.jpg
│   ├── lime.jpg
│   ├── mixed_bowl.jpg
│   ├── morphology.png
│   ├── orange.jpg
│   ├── red_apple.jpg
│   └── strawberry.jpg
│
├── chessboard.png
├── morphology.png
├── mixed_fruit_bowl.jpeg
└── d14_final_orange_pipeline.jpg
```

Large Fruits-360 datasets used during experimentation are excluded from version control through `.gitignore.

## Key Results

| Technique              | Result                                                  |
| ---------------------- | ------------------------------------------------------- |
| HSV Segmentation       | Isolated fruits based on color                          |
| Erosion                | Reduced foreground regions and removed small structures |
| Opening                | Removed small foreground noise                          |
| Closing                | Filled small gaps and holes                             |
| Morphological Gradient | Extracted object boundaries                             |
| Top Hat                | Isolated thin bright structures                         |
| Canny `[30, 100]`      | Detected weaker edges but included more internal detail |
| Canny `[100, 200]`     | Produced a cleaner fruit outline                        |
| Harris Corners         | Detected chessboard intersections                       |
| Hough Circles          | Detected 8 of 9 round fruits                            |
| Full Pipeline          | Segmented and localized an orange with a bounding box   |

## Learning Outcomes

This project provides practical understanding of:

* Image representation and color spaces
* Binary image segmentation
* Structuring elements and mathematical morphology
* Edge detection and gradient analysis
* Corner detection
* Hough-space based circle detection
* Parameter tuning in classical computer vision
* Combining multiple image-processing techniques into an end-to-end pipeline
* Interpreting computer vision results mathematically rather than treating OpenCV functions as black boxes

## Running the Notebook

Clone the repository:

```bash
git clone https://github.com/Rameshwor34/fruit-image-processing-opencv.git
```

Navigate into the project:

```bash
cd fruit-image-processing-opencv
```

Install the required packages:

```bash
pip install opencv-python numpy matplotlib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
fruit_image_processing.ipynb
```

and execute the cells sequentially.

## Academic Context

**Course:** Image Processing
**Application:** Automated Fruit Sorting and Quality Inspection
**Submitted By:** Rameshwor Poudel

## License

This project was developed for academic and educational purposes.
