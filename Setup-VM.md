## Requirements

[VirtualBox 6.1.16 (Windows Hosts)](https://www.virtualbox.org/wiki/Downloads)<br>
[Ubuntu 20.04.1 LTS](https://ubuntu.com/download/desktop)

## Part 1 - Setup Virtual Machine

1. Install VirtualBox

2. Download the Ubuntu .iso file
   - If you already had the USB extensions pack downloaded and installed from a previously, skip to part 11.

3. Open http://download.virtualbox.org/virtualbox/

4. Select 6.1.6/

5. Select Oracle_VM_VirtualBox_Extension_Pack-6.1.6.vbox-extpack 
   - Download

6. Run VirtualBox

7. File > Preferences > Extensions 

8. Click the icon to add new package

9. Navigate to the extension pack you just downloaded

10. Select and press ok

11. Shutdown and restart VirtualBox

12. Select New

13. Give it a name: "ubuntuVM"

14. Leave Machine folder the way it is

15. Type: Linux

16. Version: Ubuntu 64-bit

17. Click Next

18. Give it 2GB of RAM (2048 MB)

19. Click Next

20. Create Virtual hard disk

21. VDI (Virtual Disk Image)

22. Dynamically allocated

23. Give it 20 GB

24. Click Start

25. Select start-up disk: Click the folder with green arrow

26. Click add

27. Select the ubuntu.iso file you downloaded

28. Click Start
    - It should now start building your virtual Machine

29. Select English and "Install Ubuntu"

30. Keyboard layout (UK)

31. Check boxes
    - Minimal installation
    - Download updates while installing
    - Install third party software 

32. Erase disk and Install ubuntu

33. Click Continue

34. Select Dublin

35. Fill in username and passwords

36. Click Continue

37. Once updates are installed restart ubuntu (Dont shut down Virtual Box)

38. When prompted to remove installiation medium just press enter

39. Enter username and password

40. Skip all the stuff about connecting google accounts

41. Finished

## Part 2 - Setup WebCam on linux VM

42. When you start the VM ensure the webcam is available
    - At the very top of the screen
    - Devices > Webcams > Your camera > Click

43. Make sure this box is ticked (Might have to do it everytime you retart the VM)

44. Open ubuntu software (App for download apps)
    - Open search
    - Type: Camorama
    - Install camorama webcam viewer 

45. Once its installed open it to make sure its working

46. Finished

## Part 3 - Getting openCV and dLibs working

47. Open the linux terminal (Press windows button and type: ter and press enter)

48. To Find out your installed version of python type: 
    - $ python3 --version

49. You should have version 3.6.9 by default in ubuntu 18.04 
    - Do not EVER upgrade to ubuntu 20 if asked.. It will also install python 3.8 and break openCV/dLibs

50. In terminal type: 
    - $ sudo apt-get update
    - $ sudo apt install python3-pip
    - press Y to continue

51. Check version of pip type:
    - $ pip3 --version
    - We type pip3 because we are using python3. Regular pip if for python2 users.
    - pip3 is basically a python3 package manager. Kind of like npm for doing Angular/React

52. To install openCV 3.4 using pip type:
    - $ pip3 install opencv-python==3.4.5.20
    - The newer 4.0x versions of openCV are buggy and dont work properly, so use openCV 3.4

53. To check if openCV installed correctly open the python command terminal by typing:
    - $ python3
    - $ import cv2
    - $ cv2.__version__

54. If it worked you should see version 3.4.5

55. To close the python terminal type: 
    - $ quit()

56. Close and reopen the terminal

57. Type the following commands:
    - $ sudo apt-get update
    - $ sudo apt-get install build-essential cmake
    - $ sudo apt-get install libopenblas-dev liblapack-dev 
    - $ sudo apt-get install libx11-dev libgtk-3-dev
    - These are tools used to compile source code and GUI functions for openCV

58. Once the updates are installed. Shut down the terminal and reopen it

59. Enter the commands
    - $ pip3 install numpy
    - $ pip3 install dlib

60. wait for the install to finish (It takes a while to complie it)

61. To check if dLibs is installed, open the terminal.
    - $ python3
    - $ import dlib
    - $ dlib.__version__
    - $ quit()

62. Finished
   








