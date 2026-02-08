# Overview
This page provide's an overview of Corey Kelley's contribution to the AESD Final Project.

# Video Outline
https://drive.google.com/file/d/1D_5smw8X884JqAbLE_9042BVR5u_tvMe/view?usp=sharing

The video demonstrates:

Code examples of what the main ISR does and the work which it schedules
* Scope of the project
* How the keypad driver reads which buttons were pressed
* How the keypad driver sends the key presses to the input + event logs
* A demo of the keypad logging key presses to the HDMI connection

# Challenges
The most difficult parts of this project were:

* Learning how to modify the DTS for a multi GPIO device
* Learning the correct things to clean build at the correct time

# Lessons Learned
The most important topics I learned from this project were:

* The importance of finding ways to expedite processes such as writing scripts
* Writing documentation so that coming back to things is easier (this was done via this wiki)
* Utilizing tools such as SSH to speed up development processes rather then flashing a new image each time is key when doing driver development.