Welcome to the WorkshopPosenet wiki!



Workshop PoseNet BA Computational Arts

## Introduction

Can you tell me what you know about machine learning, P5 and ml5? 

Online discussion here in [padlet](https://padlet.com/uoctaviani1/ba-computational-arts-posenet-workshop-cd4iqiukb7pzzcef)

How would you detect human pose? 

"Pose estimation refers to computer vision techniques that detect human figures in images and video, so that one could determine, for example, where someone’s elbow shows up in an image."

[https://miro.medium.com/v2/resize:fit:1400/0*xPCkSFc5A2Yt8OsN](https://miro.medium.com/v2/resize:fit:1400/0*xPCkSFc5A2Yt8OsN)

“PoseNet is a machine learning model that allows for Real-time Human Pose Estimation.”

Reading materials:

1. [ml5.js: Pose Classification with PoseNet](https://www.youtube.com/watch?v=FYgYyq-xqAw) Coding Train 
2. [ml5 reference for PoseNet](https://learn.ml5js.org/#/reference/posenet) 
3. Information about Posenet [Move Mirror](https://medium.com/tensorflow/move-mirror-an-ai-experiment-with-pose-estimation-in-the-browser-using-tensorflow-js-2f7b769f9b23) 
4. Next gen [Tensorflow Movenet](https://blog.tensorflow.org/2021/05/next-generation-pose-detection-with-movenet-and-tensorflowjs.html)

Examples of Implementation:

[https://lav.io/projects/training-poses-installation/](https://lav.io/projects/training-poses-installation/)

[https://experiments.withgoogle.com/billtjonesai](https://experiments.withgoogle.com/billtjonesai)

[Beat Saber using Posenet](https://dev.to/devdevcharlie/playing-beat-saber-in-the-browser-with-body-movements-using-posenet-tensorflow-js-36km) 

Discussion:

What would you like to do with PoseNet?

Send answer and ideas in [padlet](https://padlet.com/uoctaviani1/ba-computational-arts-posenet-workshop-cd4iqiukb7pzzcef)

### *Warm-Up Exercise ***

30 minutes

 Posenet using webcam input:

- Set up canvas on [P5](https://editor.p5js.org/)
- Open [ml5.js](https://learn.ml5js.org/#/reference/posenet)
- Find PoseNet in ml5.js
- [Open PoseNet in P5 editor](https://editor.p5js.org/ml5/sketches/PoseNet_webcam)
- Duplicate the sketch (use your p5 account/register for one)
- Run the code
- Explore

Another example sketch from [coding train for Pose Estimation](https://editor.p5js.org/codingtrain/sketches/ULA97pJXR)

### References

- [Posenet](https://storage.googleapis.com/tfjs-models/demos/pose-detection/index.html?model=posenet)
    - [ml5.js: Pose Estimation with PoseNet](https://www.youtube.com/watch?v=OIo-DIOkNVg)
    - [ml5.js: Pose Classification with PoseNet](https://www.youtube.com/watch?v=FYgYyq-xqAw)
    - [ml5.js: PoseNet webcam](https://editor.p5js.org/ml5/sketches/PoseNet_webcam)
    - [ml5.js: PoseNet image](https://editor.p5js.org/ml5/sketches/PoseNet_image_single)
- Google Sketchbook

[https://github.com/googlecreativelab/posenet-sketchbook](https://github.com/googlecreativelab/posenet-sketchbook)

- [JavaScript exercise](https://learnjavascript.online/)
- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [JSON](https://www.json.org/json-en.html) & [quick intro to JSON](https://www.youtube.com/watch?v=iiADhChRriM)
- [Machine Learning](https://www.notion.so/Dev-Ideas-9961342b1b9740f983ae911cf1dc4e7a)
- [Tensorflow PoseNet](https://blog.tensorflow.org/2018/05/real-time-human-pose-estimation-in.html)

## **Second session**

### Tutorial

Start by investigating how the PoseNet script operates and compare with one of the other tools references before. How is the body perceived? what is considered a ‘body’?

[https://editor.p5js.org/codingtrain/sketches/ULA97pJXR](https://editor.p5js.org/codingtrain/sketches/ULA97pJXR)

Reference 

[Coding Train Posenet](https://www.youtube.com/watch?v=OIo-DIOkNVg)

### Quick Pose Classification using PoseNet and Teachable Machine

[https://teachablemachine.withgoogle.com/train/pose](https://teachablemachine.withgoogle.com/train/pose)

You can use the model obtained from Teachable Machine into P5 editor.

### PoseNet using image as input

(Optional if have extra time otherwise can be used in the next workshop)

Match Pose Exercise

- Set up canvas on [P5](https://editor.p5js.org/)
- Run the posenet on your preferred image. [Example sketch](https://editor.p5js.org/plaupla/sketches/daP6XXgBe)
- Save the JSON data
- Use similarity measure to calculate the similarity between your input (webcam) compared to your saved image JSON data. Example sketch for similarity pose
- Add your image and change the JSON file with your own.
- Run the code.

Wrap up and summary

Homework:

Think about ideas on how you would like to use this.

# Class 2. 16 March 2023

Pick up on last week questions and follow up on this workshop 

### Apply PoseNet to a video

P5 sketch example

- Set up canvas on [P5](https://editor.p5js.org/)
- Get a video you would like to try
- Upload the video to sketch
- Run the posenet on your preferred video using this base code: [example sketch](https://editor.p5js.org/plaupla/sketches/LkJuJSbvl)

Quick Reminders:

Machine Learning coding train

[https://www.youtube.com/watch?v=jmznx0Q1fP0&list=PLRqwX-V7Uu6YPSwT06y_AEYTqIwbeam3y&index=2](https://www.youtube.com/watch?v=jmznx0Q1fP0&list=PLRqwX-V7Uu6YPSwT06y_AEYTqIwbeam3y&index=2)

What is machine learning?

Examine data and try to make sense of that data. Teach machine to learn a pattern of the data.

“Field that teach machine the ability to learn without being explicitly taught or programmed. “ Arthur Samuels (1959).

ml5 Javascript library and reading material for ml5 [https://itp.nyu.edu/adjacent/issue-3/ml5-friendly-open-source-machine-learning-library-for-the-web/](https://itp.nyu.edu/adjacent/issue-3/ml5-friendly-open-source-machine-learning-library-for-the-web/)

More information about Machine Learning:

[Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) 

[Coursera Machine Learning (audit for free)](https://www.coursera.org/specializations/machine-learning-introduction)

[Tensorflow MoveNet in colab](https://colab.research.google.com/github/tensorflow/tensorflow/blob/master/tensorflow/lite/g3doc/tutorials/pose_classification.ipynb) 

[AI, ML & DL](https://towardsdatascience.com/understanding-the-difference-between-ai-ml-and-dl-cceb63252a6c)

PoseNet

**Building on Pre-Trained Models**

examples:

[https://pose.yee.gd/](https://pose.yee.gd/) using posenet 

[https://experiments.withgoogle.com/billtjonesai](https://experiments.withgoogle.com/billtjonesai) body, movement, dance. posenet.

**What can you alter:**

1. States

Input

Process

Result

Output (your creativity)

1. Interactivity

[https://github.com/googlecreativelab/posenet-sketchbook/tree/master/sketches](https://github.com/googlecreativelab/posenet-sketchbook/tree/master/sketches)

1. P5 things that you can change. 

Use the example sketch in P5 as starting point, which then you can retrain (to some extent)

p5 references [https://p5js.org/reference/](https://p5js.org/reference/)

**Javascript:**

Basic programming in JS

[https://www.educative.io/answers/what-are-the-basic-fundamental-concepts-of-programming](https://www.educative.io/answers/what-are-the-basic-fundamental-concepts-of-programming)

[JavaScript basics - Learn web development | MDN](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics)

[https://learnjavascript.online](https://learnjavascript.online/app.html?id=1435)

variable:  const and let

functions: functions, return.

condition: If…else

 

**References:**

Samuel, A. L. (1959). Some studies in machine learning using the game of checkers. *IBM Journal of research and development*, *3* (3), 210-229.