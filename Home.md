**Welcome to the ShortTrack AI Editor Wiki!**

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
| OCR module        | Dong Seop Lee | dongxieli@kakao.com |

# System Architecture
<img src="https://user-images.githubusercontent.com/87708360/234641008-7bcb9bf7-69d8-4b02-928e-37558673a1a6.png" width="800" height="500">

The structure of our implemented program are above.
If you put the original short track video as an input, the video is divided into frames and then these frames are passed to the object detection, OCR, and STT modules.
Afterwards, each module stores and returns highlight element scores for each frame, and the scores are combined in the score analysis part.
Also, after onehot encoding the results of the module in the XGBoost part, whether it is a highlight event is classified and predicted as 0,1.
Afterwards, the results of these two parts are combined to determine the final highlight frame index, and the frames are combined to make the final output video.


# Web version

<img src="https://github.com/GCU-Team5/ShortTrack_AI_Editor/assets/105492261/ceb3d8cc-96dd-4faf-9b13-67a973ace3f1" width="800" height="500">



# Used technologies

## 1. Object Detection
<img src="https://github.com/GCU-Team5/ShortTrack_AI_Editor/assets/105492261/d22d235f-ecb1-4e31-87a2-f783c09959cc" width="800" height="500">




The object detection is used to detect specific objects(Skating/ Fall down/ Start/ Finsh) in ShortTrack videos using the YOLOv5 model. This code allows you to specify a target object to detect and a threshold for the confidence of detection. It uses the Torch library for deep learning and image processing.

### Prerequisites

- Python
- PyTorch
- Torchvision
- YOLOv5

### Installation

To use the ShortTrack object detection code, follow these steps:

1. Install Python if it is not already installed.

2. Install the required Python packages by running the following command:

3. Clone the YOLOv5 repository by running the following command:
     $ git clone https://github.com/ultralytics/yolov5.git

4. Change to the YOLOv5 directory:
     $ cd yolov5

5. Download the pre-trained YOLOv5 model weights by running the following command:
     $ wget https://github.com/ultralytics/yolov5/releases/download/v5.0/best.pt

6. Define the target object and detection threshold:
     $ target = 'fall_down'  # Target object
     $ threshold = 0.7  # Detection threshold

7. Interpret the results:

The scores variable contains the object detection scores for each frame in the video. Each score represents the number of instances of the target object detected in the corresponding frame.

You can process the scores further based on your requirements.

Notes
Make sure to have the required dependencies installed before running the code.

The code assumes that the ShortTrack videos are stored in the ./images/temp/ directory. You may need to modify the file paths according to your specific setup.

The code uses a pre-trained YOLOv5 model (best.pt) for object detection. If you want to use a different model or train your own model, refer to the YOLOv5 documentation for instructions.

The code currently supports the following target objects: 'fall_down', 'skating', 'start', 'finish'. You can modify the target_id_to_name and target_name_to_id dictionaries to include additional target objects if needed.

Feel free to experiment with different target objects and thresholds to achieve the desired object detection results.





## 2. OCR (Optical Character Recognition)

<img src="https://github.com/GCU-Team5/ShortTrack_AI_Editor/assets/105492261/d4eb6de6-8c6b-4e31-a823-87b2756041d0" width="800" height="500">




### Google Cloud Vision API

OCR (Optical Character Recognition) using the Google Cloud Vision API extracts text from images. 
It processes a series of images and analyzes the extracted text to find specific keywords related to short track speed skating race results.
The required libraries are imported: 

* **'glob'** for file handling.
* **'cv2'** for image processing.
* **'google.cloud.vision'** for the Google Cloud Vision API.

The function **'ocr_recognition'** is defined. It takes a parameter **'count'** which represents the number of frames to process.

The Google Cloud Vision API credentials are set using the **'os.environ'** function.

A client for the Google Cloud Vision API is created using **'vision.ImageAnnotatorClient()'**.

The code uses the **'glob'** module to get a list of image file paths in a specific directory.

A loop is initiated to process each image:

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


## 3. STT
<img src="https://github.com/GCU-Team5/ShortTrack_AI_Editor/assets/105492261/716f6704-0c85-458a-ab94-7ad4a23a1b66" width="800" height="500">

### Required Libraries 
The code imports the following necessary libraries:
- os
- json
- io
- google.cloud.storage
- google.cloud.speech
- scipy.io.wavfile
- numpy
- matplotlib.pyplot
- moviepy.editor

### Functions
The code defines the following functions:
1. `Frequency_score(keyword_time, frame_time, frame_freq)`: This function calculates the frequency score based on provided keyword time information, frame time, and frame frequency.
2. `keyword_detection(word_time, frame_time)`: This function calculates the speech-to-text (STT) score based on provided word time information and frame time.

### Main Function (STT_detection) 
The main function, `STT_detection`, performs the following steps:
1. Convert a video file (mp4) into a WAV audio file using the `moviepy.editor` library.
2. Read the WAV file using `scipy.io.wavfile` to obtain the sample rate and audio data.
3. Calculate the time and frequency information from the audio data.
4. Set up the necessary credentials for using the Google Cloud Speech-to-Text API.
5. Upload the WAV file to Google Cloud Storage.
6. Perform speech-to-text conversion using the Google Cloud Speech-to-Text API and extract word time offsets.
7. Categorize the word time offsets based on predefined keyword lists (keyword, keyword2, keyword3) and store them in separate lists (word_time, word_time2, word_time3).
8. Call the `keyword_detection` and `Frequency_score` functions to calculate the scores for each frame of the video based on the word time offsets and frequency information.
9. Calculate the total score for each frame by summing the scores from different categories (score, score2, score3, score4).
10. Print the total score.
11. Return the total score and a list (xg_list) that represents the presence of keywords and frequency information for each frame.

Note: The code you provided does not include the implementation for writing the wiki. Please provide more details on how you want the wiki to be generated or written.

## 4. XGBoost Algorithm

Also, we tried to make our highlight extraction algorithm as close as possible to broadcasters' highlight videos. However, when we manually modify the weights of the algorithm to exactly match the broadcaster's standards, it was difficult to determine whether we were improving the algorithm correctly because we judged only based on our own subjectivity. To solve this, we used XGBoost, a machine learning algorithm, to make it possible for us to extract highlight videos according to the broadcaster's standards.

<img src="https://github.com/GCU-Team5/ShortTrack_AI_Editor/assets/87708360/b252a27e-36cf-4ec2-98ed-c40564272e38" width="800" height="500">


we made the various highlight extraction elements we use into a feature, encode the feature with 0 and 1 in the original game video, and answer whether the frame was an important event included in the broadcaster's highlight video. We created training data by labeling it with labels 0 and 1, and trained XGboost model based on it.
Finally, we used the trained XGBoost model to predict whether the current frame is included in the highlight video, and added this as one of the highlight criteria to improve our extraction criteria and accuracy.



## 5. Frame editing
<img src="https://github.com/GCU-Team5/ShortTrack_AI_Editor/assets/105492261/4d7fdeb1-1f22-4ae4-ad2c-e64a33f6670c" width="800" height="500">


**Video Divided, Merge, and Highlight Extraction**

Frame editing part divides a video into frames, merges the frames back into a video, and extracts highlights from the video.

### Video Division

The first step is to divide the video into frames. This is done by calling the `divide_video()` function. The `divide_video()` function takes two arguments: the input video file and the output directory. The output directory will contain the divided frames.

The `divide_video()` function uses the `ffmpeg` library to divide the video into frames. The `ffmpeg` library is a free and open-source cross-platform multimedia framework.

The `divide_video()` function uses the following steps to divide the video into frames:

1. Open the input video file.
2. Get the video frame rate.
3. Create a new directory for the output frames.
4. For each frame in the input video file:
    * Write the frame to the output directory.

### Video Merging

The next step is to merge the frames back into a video. This is done by calling the `merge_video()` function. The `merge_video()` function takes two arguments: the input directory and the output video file. The output video file will contain the merged frames.

The `merge_video()` function uses the `ffmpeg` library to merge the frames back into a video.

The `merge_video()` function uses the following steps to merge the frames back into a video:

1. Open the input directory.
2. Get the list of frames in the input directory.
3. Create a new video file for the output video.
4. For each frame in the input directory:
    * Write the frame to the output video.

### Highlight Extraction

The final step is to highlights from the video. This is done by calling the `highlights()` function. The `highlights()` function takes two arguments: the input video file and the output directory. The output directory will contain the extracted highlights.

The `highlights()` function uses the following steps to highlights from the video:

1. Divide the video into frames.
2. Send the divided frames to each module.
3. Collect the scores from each module.
4. Process the XGBoost data.
5. Select a certain score or higher as a highlight element based on the extracted highlight score.
6. Merge the video.
7. Produce a highlight image.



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

# 






