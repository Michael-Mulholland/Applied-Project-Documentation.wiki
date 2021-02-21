1. Open http://download.virtualbox.org/virtualbox/

2. Select 6.1.6/

3. Select Oracle_VM_VirtualBox_Extension_Pack-6.1.6.vbox-extpack 
   - Download

4. Open VirtualBox

5. File > Preferences > Extensions 

6. Click the icon to add new package

7. Navigate to the extension pack you just downloaded

8. Select and press ok

9. Create a new VM from the previous guide. I found doing the "minimal installiation" to be perfect as we will be installing our own camera software 

10. When you start the VM ensure the webcam is available
    - At the very top of the screen
    - Devices > Webcams > Your camera > Click

11. Make sure this box is ticked (Might have to do it everytime you retart the VM)


12. Install webcamoid
    - Open terminal
    - sudo apt-get update
    - sudo apt-get install webcamoid 

13. Once its installed rn webcamoid to ensure its working

14. Finished