# AR & Camera Library Exploration

## Proof of Concept - AR object detection on Android (By Hyun Jin Lee)

### 1. Objective of PoC 🥅
* Using ARCore, ML kit in Android SDK 36 environment
* Fast object detection on current camera screen
* Anchoring labels to detected objects in real-world

### 2. Features developed in PoC ✅
* Fast Object detection using the device camera.
* Tracking of detected objects in the AR scene.
* Overlaying simple 2D information (text labels) on detected objects.
* Simple Color Detection using K-Nearest Neighbors algorithm.
* Logging detection events (success/failure) to the console.
* Deleting AR objects in camera screen.
* APK Deployment of AR Object Detection Application

### 3. Object Detection with ML Kit PoC Details 🔎
#### Object Detection Process
ARCore captures the current camera screen. The initial returned image is a YUV formatted image. The detection model works on RGB images, so we convert YUV to RGB. Then, we rotate the image to be up-right for better model performance.

The object detection model analyzes the preprocessed image and outputs detected objects with predicted labels, confidence scores, and bounding boxes for the objects. The Google ML Kit API helps with these tasks. ML Kit provides configuration for custom models. Moreover, the ML Kit API analyzes the metadata of a custom model and performs preprocessing for images, such as normalizations. It also finds the labels of the custom model and generates output in text, not a logit vector.

#### Object Detection Model
Mobilenet_v3 by Google is used for object detection. The input images are expected to have color values in the range [0,1], following common image input conventions. The size of the input images is fixed to height x width = 224 x 224 pixels. The output is a logits-vector with [batch_size, 1001], where 1001 is the number of label classes.

### 4. ARCore PoC Details 👓✨
#### AR view
After detection, ARCore calculates the 3D coordinate of objects and anchors 2D information (labels of objects) on the detected objects. Anchored labels are fixed in the 3D coordinates of the real world.

When the user clicks the clear button, all AR objects (anchored information) are deleted immediately.

### 5. Implementation Examples 👍
<img src="https://github.com/user-attachments/assets/4fd6298b-7baa-4d73-b6b1-1f919325eee4" width="400px" height="400px"/>

Object Detection

<img src="https://github.com/user-attachments/assets/e8c3c8dd-e684-4dce-b50f-30f83595b8a8" width="300px" height="400px"/>

Anchored in 3D coordinate


### 6. Technical Specifications 🛠️
#### Target platform
Android, with Android SDK 36, gradle 8.13, gradle JDK 21.0.6

#### Prerequisite
The latest version of Google Play Services for AR is REQUIRED for executing the ARCore application.
You cannot use virtual devices implemented in Android Studio for testing and debugging activities that use ARCore. In the PoC application, the installation of Google Play Services for AR and Camera Permission is forced.

AndroidManifest.xml configuration:
```
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera.ar" android:required="true"/>
<uses-feature android:name="android.hardware.camera" android:required="true" />
...
<meta-data android:name="com.google.ar.core" android:value="required" />
```
#### Key Libraries & APIs
##### Google ARCore SDK (`com.google.ar:core:1.50.0`)

The core SDK for Google Play Services for AR (ARCore). It is the foundation for building any augmented reality experience on Android. It supports Environment Detection, Motion Tracking, and Rendering Virtual Objects.

##### Google ML Kit API (`com.google.mlkit:object-detection:17.0.2`, `com.google.mlkit:object-detection-custom:17.0.2`)

A mobile SDK that brings Google's on-device machine learning expertise to Android and iOS apps. These specific libraries allow the loading and use of custom-trained TensorFlow Lite (.tflite) models.

#### Other dependencies (not required, substitutable)
These dependencies are configured in the application-level gradle file.

`org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2`:
Main library for Kotlin Coroutines to handle asynchronous code.\
`org.jetbrains.kotlinx:kotlinx-coroutines-play-services:1.10.2`:
Helper library to easily use coroutines with Google Play Services APIs.\
`androidx.appcompat:appcompat:1.7.0`:
Provides backward compatibility for newer platform features on older Android versions.\
`androidx.coordinatorlayout:coordinatorlayout:1.3.0`:
A powerful layout library for coordinating animations and interactions between UI views.\
`androidx.lifecycle:lifecycle-common-java8:2.9.4`:
Helps create lifecycle-aware components to prevent memory leaks and crashes.\
`com.google.android.material:material:1.12.0`:
Provides the official implementation of Google's Material Design components.\
`de.javagl:obj:0.4.0`:
A simple library for loading 3D geometry from OBJ files.

### 7. Follow-up Tasks 📝
#### Implementing Suitable Detection Model
Consider using a light on-device generative AI model for analyzing objects, such as the ML Kit GenAI API or Gemma 3. This can provide a comprehensive description of objects. Analysis of model latency and capacity is required. The required feature is identifying 음양오행 (Yin-Yang and Five Elements) from an object on camera and anchoring 음양오행 AR objects to the real world. An advanced object detection model with color and context awareness is required.

#### Making AR Objects
Interactible 음양오행 AR object implementation is required.

#### Better AR Camera Experience
The current Camera API does not offer complex camera control. Upgrade to the CameraX API to add auto-focus, tap-to-focus, camera zoom, preview image, and other camera interactions. The PoC project only provides object detection when a scan button is clicked. Consider providing detection in real-time (with a trade-off in latency).

### 8. References 📚
[[Official ARCore document | https://developers.google.com/ar?hl=ko]] \
[[Official ML Kit document | https://developers.google.com/ml-kit]]

#### Sample ARCore applications:
[[https://github.com/googlesamples/arcore-ml-sample]] \
[[https://github.com/google-ar/arcore-android-sdk/tree/main]]

#### mobilenet_v3 model:
[[https://www.kaggle.com/models/google/mobilenet-v3]]




# Metadata Extraction & Processing Tools
