# Image and Video Analytics practicals

The eight Image and Video Analytics practicals as Google Colab notebooks, using PIL, OpenCV and Matplotlib.

| # | Practical | Notebook | One file | Colab |
|---|---|---|---|---|
| 1 | Image Acquisition, Cropping, Format Conversion and Basic Manipulation using PIL and OpenCV | [view](practical-1.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-1.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-1.ipynb) |
| 2 | Histogram Equalization and CLAHE for Contrast Enhancement | [view](practical-2.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-2.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-2.ipynb) |
| 3 | Image Smoothing, Sharpening and Edge Detection using Sobel and Canny | [view](practical-3.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-3.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-3.ipynb) |
| 4 | Feature Detection and Matching using SIFT and ORB | [view](practical-4.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-4.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-4.ipynb) |
| 5 | Fourier Transform and Morphological Operations | [view](practical-5.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-5.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-5.ipynb) |
| 6 | Homography Estimation and Image Panorama Stitching | [view](practical-6.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-6.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-6.ipynb) |
| 7 | Video Acquisition and Frame Extraction using OpenCV | [view](practical-7.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-7.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-7.ipynb) |
| 8 | Face Detection in Video using the Haar Cascade Classifier | [view](practical-8.ipynb) | [download](https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-8.ipynb) | [open in Colab](https://colab.research.google.com/github/ahadarshx/image-video-analytics/blob/main/practical-8.ipynb) |

## Open or download one notebook

You don't need the whole repository.

- **Colab (easiest):** click **open in Colab** in the table. The notebook opens straight from GitHub, ready to run.
- **Browser download:** open the notebook on GitHub and click the download button (**Download raw file**) at the top right of the file. To use it in Colab, go to **File > Upload notebook**.
- **Terminal (Windows, macOS, Linux):**

  ```
  curl -LO https://raw.githubusercontent.com/ahadarshx/image-video-analytics/main/practical-1.ipynb
  ```

  Change the number for another practical.

Avoid right-click "Save link as" on the GitHub page itself: that saves the web page, not the notebook.

## Input files

- Practicals 1, 2, 3 and 5 ask you to upload an image when you run them.
- Practicals 4 and 6 ask for two overlapping photos of the same scene.
- Practicals 7 and 8 ask for a YouTube link and download the video themselves.

The notebooks use `google.colab` and `!pip`, so they are meant for Colab. To run one in local Jupyter, replace
the `files.upload()` lines with your own file name, for example `image_name = "photo.jpg"`.
