These steps have to be followed to update the motor firmware using Linux.

1. Download the latest drivers from http://sourceforge.net/projects/darwinop/files/Software/Main%20Controller/Source%20Code/.

2. Copy the zip folder which was downloaded, onto the Darwin.

3. Extract the files into a new folder on the Darwin.

4. Open the "build" folder, and edit the Makefile to remove the "LinuxCamera.0" line

5. Execute "make clean" and then "make" to compile the files.

6. Go to the "project/firmware_installer/" folder and "make" there.

7. An executable file, "firmware_installer" should now be present in this folder. Run "./firmware_installer".

8. Select the first option, "CM-730 firmware installation" and proceed to update.

9. Then run, "Dynamixel firmware installation" and proceed to update.

---------------------------------------------------------------------------------------------------------------
Troubleshooting 

- If you get errors at the end of step 9, it could be due to baud rate differences in the motors. Ensure that all motors are at a baud rate of 1MHz.

- THE BAUD RATES ALWAYS CHANGE!!!! More specifically, when you update the firmware. But more often than not, all errors are due to baud rate differences.

