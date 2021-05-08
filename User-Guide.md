Prior to starting to capture the eye data, the user should correctly position them selves in-front of the device and get into a comfortable seating position. 

A distance of approximately 40cm (16 inches) away from the webcam is optimal.

<p align="center">
  <img width="400" height="300" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/fig6.PNG">
</p>

The viewing angle in-front of the device must also be consistent while capturing eye data. The user should be looking directly forward with their face perpendicular to the camera. The width of the viewing window for OpenCV is approximately 15 cm wide. Given the user is sitting approximately 40 cm away this gives a total viewing angle of 21.2°.

<p align="center">
  <img width="400" height="300" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/fig7.PNG">
</p>

The user will have a number of options for both creating and processing eye tests. They are as follows:
- Baseline Test
- Injury Test
- Read Baseline
- Read Injury Test

***

## Baseline Test
The first capture is the base-line test. This is taken when the individual is in a non-injured state.

Enter in the following data:
```
Enter ID
Enter Name
```
And then click the Submit button.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/Baseline.PNG">
</p>

The threshold slider can then be adjusted to suit the lighting conditions and detect the eyes. The head should be placed in the center of the screen, with the red dot in the cross section between the two eyes. 

<p align="center">
  <img width="460" height="200" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/Slider.PNG">
</p>

When the user is ready they can press ”R” to begin the eye test. After the eye test has concluded the data will be stored in the baseline database and the user will be returned to the main menu.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/Capture.PNG">
</p>

***

## Injury Test

The injury test will occur after the individual has had a suspected concussive injury.

Enter in the following data:
```
Enter ID
Enter Name
Enter Activity
Enter Description
```
And then click the Submit button.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/InjuryTest.PNG">
</p>

The threshold slider can then be adjusted to suit the lighting conditions and detect the eyes. The head should be placed in the center of the screen, with the red dot in the cross section between the two eyes. 

<p align="center">
  <img width="460" height="200" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/Slider.PNG">
</p>

When the user is ready they can press ”R” to begin the eye test. After the eye test has concluded the data will be stored in the baseline database and the user will be returned to the main menu.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/Capture.PNG">
</p>

***










## Read Baseline

Enter in the following data:
```
Enter File Name
```
And then click the Submit button.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/ReadBaseline.PNG">
</p>

***

## Read Injury Test

Enter in the following data:
```
Enter File Name
```
And then click the Submit button.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/ReadInjuryTest.PNG">
</p>

***

Once the Read Baseline test or the Injury Test is run, the eye data that is then read from the server and is presented to the user in a series of graphs using matplotlib. 

The first graph is the default plotted eye data..

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/fig8.PNG">
</p>

The second is a combination of kmeans clustering with scatter and plot.

<p align="center">
  <img width="460" height="400" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/fig9.PNG">
</p>

The default image generated from the eye data is then processed by keras using the pre-trained model. The results of the image classification are then displayed in the terminal.

<p align="center">
  <img width="1100" height="50" src="https://github.com/Michael-Mulholland/Applied-Project-Documentation/blob/main/Images/fig10.PNG">
</p>

***

* [Home](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki)
* [Getting openCV and dLibs working](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/Getting-openCV-and-dLibs-working)
* [MongoDB Setup](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/MongoDB-Setup)
* [User Guide](https://github.com/Michael-Mulholland/Applied-Project-Documentation/wiki/User-Guide)