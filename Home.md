# cv2utils

Motion detection and image recognition utilities for robots.  Built on OpenCV.

## What is cv2utils?

cv2utils is a collection of tools for implementing motion tracking and image recognition using opencv2 and python.  The primary component is the Tracker class, which monitors a continuous video stream looking for configurable motion detection events which will then trigger user-defined handler functions.  The motion events pass frames and detection metadata to the handlers to enable them to respond accordingly.

In addition, there are a number of utilities and pre-defined handlers for doing things like printing out detection metadata, logging events, saving images with motion detection contours identified, and more.  In the examples folder there is a working reference implementation that identifies motion and steers a pan/tilt servo to aim at the moving object.  

The tools were designed for Raspberry pi robotics projects, but should work equally well with any opencv2 / python setup.  It works with both USB cameras and with the Raspberry Pi camera.  

## Pre-requisites and setup

You must have python and opencv2 installed.  Installation of opencv on the raspberry pi can be somewhat involved, but this site has excellent guides getting up and running:

[PyImageSearch](http://www.pyimagesearch.com/2015/07/27/installing-opencv-3-0-for-both-python-2-7-and-python-3-on-your-raspberry-pi-2/)

My setup uses python3 (v. 3.4.2) and OpenCV (v. 3.1.0).  I have not validated proper function against other versions at this time.  Using a Raspberry Pi 3, I have been running at 18-24fps (which can drop down to 12-15fps when many motion detection events are being triggered, depending on handling logic).

## How it works

The Tracker class monitors a video stream from a camera and looks for motion.  When motion is detected, user-defined event handlers will be triggered if certain criteria are met.  

The motion detection algorithm uses frame differencing on all sequential frames read by the camera.  Some morphological filtering (dilation and erosion) is done to eliminate spurious events and to "plug holes" in larger motion regions.  Frame deltas are then thresholded, and contours are generated from all detected motion. 

The frames and contours are then fed into detection events (implemented with instances of the Event class).  Users can add any number of detection events with differing detection criteria and handler functions.  An event triggers when the following (user-defined) criteria are met:

* At least one motion contour of sufficient area A is identified
* on at least N sequential frames
* and the time since last triggered event of same time is >= T

The tracker leverages CV2 for camera interaction and most image processing tasks.

### Handler functions

A handler function is any user-defined function that matches the signature:

    def my_handler_fun(contours, images, state):
        # Do something with metadata and motion frames

The passed variables include:

* contours - a list of region contour objects (themselves lists of points) bounding all detected motion regions
* images - a 3-tuple consisting of the previous frame, current frame, and difference image at the time the event was triggered
* state - any user-defined structure for handling state information needed across detection events.  Detection events need to be initialized with initial state upon creation - they will pass the state object into handlers whenever detection events are triggered.  Use of state data is optional and handler-dependent.

The included example in mtrack2.py uses state to store servo motor positions, which are updated on detection events to steer the camera toward motion regions.  

### Event Logging

The Tracker uses the Python logging framework to alert to console and file output.  Logged detection events are automatically time-stamped.  Customized handler functions can tie into the Tracker's logging framework to publish event detection metadata (number detection regions, detection centroids, name of files written, etc.) 

## ToDo

Here is a list of planned enhancements:

* Add event names for better logging visibility when using multi-event detection [In progress]
* More customizable detection logic - generalize detection framework [In progress]
* Add logging options with event detection metadata to the Event class [In progress]
* Add image/face recognition functionality
* Add video capture functionality for triggered events
* Add threading to enable higher frame rates and to reduce drop in frame rate under heavy detection load 
* More flexible control over detection algorithm including dilation, erosion, and thresholding behavior [In progress]