Welcome to the sonmari wiki!

# Sonmari
Sign Language Translator (sign-language-to-text)

## Program Info
It is a hospital sign language translation program that translates sign language into Korean words. When the computer camera shows sign language movements, it outputs the corresponding Korean language.   
For example, if you show the camera the sign language movements such as diarrhea, cold, and runny nose, this motion is recognized and the meaning is displayed on the screen in Korean words. In addition, we have the 'reset' action, so until the program is recognizing the 'reset' action, all the translated words are displayed on the screen, enabling understanding of the sentence level.   
As a result, doctors will be able to understand the sign language movements of the deaf people and help with treatment.


## Requirements

 * Python
 * opencv, YOLOv4, PYQT5, CUDA
 * HW : GPU built-in laptop(we have NVIDIA 지포스 RTX 2070), webcam

## Hardware
   
<img src="https://user-images.githubusercontent.com/74365895/132035599-0b286730-bd4e-4b04-8e50-c774215b6876.jpg"  width="800" height="400">

You need a laptop with a built-in GPU and a webcam that shoots sign language movements.

## Summary of How To Start.

1. First of all, YOLO installation is required. You can refer to here https://wiserloner.tistory.com/m/1247 for YOLOv4 installation.
2. if you finish the YOLO installation, clone our sonmari program. 
3. Go to a download folder and open command prompt.  
```
sonmari.exe
```


## How to use sonmari

Sonmari's users are doctors and patients.   
doctor asks the patient questions(For example, it's a question like "where does it hurt?")

Next, a deaf patient answers a question in sign language to the camera.

Then, the Sonmari program recognizes the sign language movement of patient, and translates it into Korean, finally outputs it on the doctor's screen.

At this time, the "reset" action is designated in advance. All recognized words are displayed on the screen until the patient takes the "reset" action so that outputs can be recognized in the form of sentences.

<img src="https://user-images.githubusercontent.com/74365895/132082420-573b5459-bdbd-4ee7-b9ad-afab2ce75651.gif"  width="800" height="450">



## Project Demo

< https://youtu.be/WgXRq9RozLM >



## YOLO Custom Training

### Why YOLO

When translation for dynamic images is implemented through the combination of RNN and CNN, there is a limitation that the speed is slow or not real-time.   
We wanted to implement both video translation and fast speed. In the process, we found YOLO, which provides real-time object detection at a high speed.   
YOLO is an open source tool that provides translation for images at a very high speed in real time.

<img src="https://user-images.githubusercontent.com/74365895/120753068-977e8a80-c545-11eb-8ac1-7914844aac8c.png"  width="800" height="400">

First of all, we have designated key images for each sign language, and we have trained key images of all words using YOLO.

Afterwards, we used Python to print out the appropriate word when all key images were recognized by yolo model.
For example, if 'Falling1' and 'Falling2' are recognized sequentially, they are printed while 'Falling'.

<img src="https://user-images.githubusercontent.com/74365895/120752859-4a9ab400-c545-11eb-9f7b-ce19e137ae6f.png"  width="800" height="400">

### Words that can be translated

we provides translation for a total of 20 words, including two, three days, a cold, runny nose, falls, diarrhea, yes, no, head, stomach, pain, hospitalization, and discharge, and initializes outputs by recognizing 'reset' movement.

<img src="https://user-images.githubusercontent.com/74365895/132034383-fb3dbb94-402a-4e70-977f-89c9e2f481f0.jpg"  width="800" height="400">

### Collecting Data

Looking at the above image, there are a total of 34 classes and at least 200-300 pieces of data are required for each class.
we collected 10,000 sheets of image data and divided them into training sets, validation sets, and test sets at a ratio of 7:1:1.

we conducted training the training set in dark clothes, and worn bright and diverse clothes clothes when train validation sets to measure the performance of YOLO accurately.

If you are planning to train for other words, we recommend you to collect data as below, wear as many angles, environments, and various clothes as possible. It is recommended to collect at least 200 to 300 sheets for each class.

<img src="https://user-images.githubusercontent.com/74365895/132083392-9f49d4c6-9ed6-4065-8f7d-f873a818c5dd.jpg"  width="400" height="400"/>   <img src="https://user-images.githubusercontent.com/74365895/132083394-cdf2f022-4623-4a78-befc-50c00c3341a8.jpg"  width="400" height="400"/>

The left side is the training set and the right side is the verification set.
After labeling the hand motion in a rectangular shape, we stored coordinate values of the box as text file.

<img src="https://user-images.githubusercontent.com/74365895/132083397-e37a0a14-046a-43a0-88c8-d834a1406ca7.png"  width="800" height="400">

### Training

When you training the data using YOLO, accuracy of model is automatically measured using validation sets in-between. Accordingly, the weight file with the best performance is automatically selected.

Also you can train the data by Google Colab not directly using YOLO, but it is not recommended because it is slow.  
We recommend to installing YOLO.

<img src="https://user-images.githubusercontent.com/74365895/132083511-cda04b4b-128b-4daa-add1-5dd76490599d.png"  width="600" height="600">

### Accuracy

Final accuracy for the test set.   
A test set was created using other people's hand gestures, and the accuracy was output for each class.

<img src="https://user-images.githubusercontent.com/74365895/132083595-f0396d20-a029-46be-9089-38191b5f26cd.png"  width="640" height="692">


## References

 * Custom Data training using YOLOv4
    * https://github.com/AlexeyAB/darknet#how-to-train-to-detect-your-custom-objects
 * YOLOv4 installation
    * https://wiserloner.tistory.com/m/1247
 * The previous sign language translation program
    * https://www.youtube.com/watch?v=7XLu7p8Vatg&t=16s
 * Test Accuracy
    * https://github.com/Cartucho/mAP
 * Labelling tool [labelImg]
    * https://github.com/tzutalin/labelImg

