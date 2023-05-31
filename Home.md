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
