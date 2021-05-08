## Getting openCV and dLibs working

1. Open the linux terminal (Press windows button and type: ter and press enter)

2. To Find out your installed version of python type: 
    - $ python3 --version

3. You should have version 3.6.9 by default in ubuntu 18.04 
    - Do not EVER upgrade to ubuntu 20 if asked.. It will also install python 3.8 and break openCV/dLibs

4. In terminal type: 
    - $ sudo apt-get update
    - $ sudo apt install python3-pip
    - press Y to continue

5. Check version of pip type:
    - $ pip3 --version
    - We type pip3 because we are using python3. Regular pip if for python2 users.
    - pip3 is basically a python3 package manager. Kind of like npm for doing Angular/React

6. To install openCV 3.4 using pip type:
    - $ pip3 install opencv-python==3.4.5.20
    - The newer 4.0x versions of openCV are buggy and dont work properly, so use openCV 3.4

7. To check if openCV installed correctly open the python command terminal by typing:
    - $ python3
    - $ import cv2
    - $ cv2.__version__

8. If it worked you should see version 3.4.5

9. To close the python terminal type: 
    - $ quit()

10. Close and reopen the terminal

11. Type the following commands:
    - $ sudo apt-get update
    - $ sudo apt-get install build-essential cmake
    - $ sudo apt-get install libopenblas-dev liblapack-dev 
    - $ sudo apt-get install libx11-dev libgtk-3-dev
    - These are tools used to compile source code and GUI functions for openCV

12. Once the updates are installed. Shut down the terminal and reopen it

13. Enter the commands
    - $ pip3 install numpy
    - $ pip3 install dlib

14. wait for the install to finish (It takes a while to complie it)

15. To check if dLibs is installed, open the terminal.
    - $ python3
    - $ import dlib
    - $ dlib.__version__
    - $ quit()

16. Finished

***
* [Home](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki)
* [Getting openCV and dLibs working](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/Getting-openCV-and-dLibs-working)
* [MongoDB Setup](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/MongoDB-Setup)
* [User Guide](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/User-Guide)
   








