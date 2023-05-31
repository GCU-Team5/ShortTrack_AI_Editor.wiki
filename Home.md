Welcome to the ShortTrack_AI_Editor wiki!

# Abstract

With the spread of smartphones and the Internet, the demand for sports highlights is growing.
In addition, users want highlights of their favorite sports events to be uploaded more quickly right after the game.
Editing highlight videos immediately after the game takes a lot of time, labor, and money, so we thought of developing an AI highlight editor to reduce these costs. We've devleoped the program within 3 modules which are Object Detection, STT, OCR. 

# Team Structure

**Total Team Size**: [4 members]

| Role               | Name   | Email   |
| ------------------ | ------ | ------- |
| Frame edit, GUI         | Dong Min Kim  | ihaha424@gachon.ac.kr  |
| Object Detection          | Yae Chan Kim  | yckim19@naver.com |
| STT module          | Min Gue Park  | kokocom0113@gachon.ac.kr |
| OCR module        | Dong Seob Lee | dongxieli@kakao.com |

# System Architecture
![image](https://user-images.githubusercontent.com/87708360/234641008-7bcb9bf7-69d8-4b02-928e-37558673a1a6.png)

The structure of our implemented program are above.
If you put the original short track video as an input, the video is divided into frames and then these frames are passed to the object detection, OCR, and STT modules.
Afterwards, each module stores and returns highlight element scores for each frame, and the scores are combined in the score analysis part.
Also, after onehot encoding the results of the module in the XGBoost part, whether it is a highlight event is classified and predicted as 0,1.
Afterwards, the results of these two parts are combined to determine the final highlight frame index, and the frames are combined to make the final output video.

# Used technologies
1. Object Detection

2. OCR

3. STT

4. Frame editing



# How to Use
**1. git clone our project**
   

     $ git clone https://github.com/GCU-Team5/ShortTrack_AI_Editor.git



**2. git clone Yolov5 on same path**
   

     $ git clone https://github.com/ultralytics/yolov5.git


**3. Install required packages for yolov5**
   

     $ pip install -r requirements.txt


**4. Also install our required packages**


**5. API key setting **


python startUI.py

# 2. OCR (Optical Character Recognition)

**OCR (Optical Character Recognition) using the Google Cloud Vision API**

OCR (Optical Character Recognition) using the Google Cloud Vision API extracts text from images. 
It processes a series of images and analyzes the extracted text to find specific keywords related to short track speed skating race results.
The required libraries are imported: 
* **'pytesseract'** for OCR.
* **'glob'** for file handling.
* **'cv2'** for image processing.
* **'google.cloud.vision'** for the Google Cloud Vision API.

The function **'ocr_recognition'** is defined. It takes a parameter **'count'** which represents the number of frames to process.

The Google Cloud Vision API credentials are set using the **'os.environ'** function.

A client for the Google Cloud Vision API is created using **'vision.ImageAnnotatorClient()'**.

The code uses the **'glob'** module to get a list of image file paths in a specific directory.

* A loop is initiated to process each image:

* The image file is read and its content is stored in the **'content'** variable.

* An instance of **'vision.Image'** is created using the image content.

* The **'client.text_detection'** function is called with the image to perform OCR and extract text annotations.

* The extracted text is stored in the **'texts'** variable.

* The content is processed and relevant information such as lap times, rankings, and other keywords are extracted and stored in variables.

* A score is calculated based on the extracted information, and the score is added to a list.

After processing all the images, the function **'rankingChangeScore'** is called to calculate the score for any ranking changes that occurred during the race.

The final score list and the xg list (a list indicating whether a ranking change occurred in each frame) are returned.

In the **__main__** block, the **'ocr_recognition'** function is called.

You need to have the required libraries installed and provide valid Google Cloud Vision API credentials. <br>
Make sure to replace the placeholder JSON file path in the code with the actual path to your credentials file.







