# cv2utils

## What is cv2utils?

cv2utils is a collection of tools for implementing motion tracking and image recognition using opencv2 and python.  The primary component is the Tracker class, which monitors a continuous video stream looking for configurable motion detection events which will then trigger user-defined handler functions.  The motion events pass frames and detection metadata to the handlers to enable them to respond accordingly.

In addition, there are a number of other utilities and pre-defined handlers for doing things like printing out detection metadata, logging events, saving images with motion detection contours identified, and more.  In the examples folder there is an implementation that identifies motion and steers a pan/tilt servo to aim at the moving object.  

The tools were designed for Raspberry pi robotics projects, but should work equally well with any opencv2 / python setup.

## Pre-requisites

You must have python and opencv2 installed.  Installation of opencv on the raspberry pi can be somewhat involved, but this site has excellent guides getting up and running:

[PyImageSearch](http://www.pyimagesearch.com/2015/07/27/installing-opencv-3-0-for-both-python-2-7-and-python-3-on-your-raspberry-pi-2/)

My setup uses python3 (v. 3.4.2) and OpenCV (v. 3.1.0).  I have not validated proper function against other versions at this time.

## ToDo

Here is a list of planned enhancements:

* More customizable detection logic