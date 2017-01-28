1. Install Python 2.7.x: https://www.python.org/downloads/

2. Extract Python in `C:\`

3. Install OpenCV 3.x.x: https://sourceforge.net/projects/opencvlibrary/files/opencv-win/

4. Extract OpenCv in `C:\`

5. Open a command prompt

6. Change the directory to the Python 2 folder `cd C:\Python27`

7. Install numpy `python.exe -m pip install numpy`

8. Install pynetworktables `python.exe -m pip install pynetworktables`

9. In a file explorer, change your directory to: `C:\opencv\build\python\2.7\x86`

10. Copy the cv2.pyd file and paste it in `C:\Python27\Lib\site-packages`

11. Check to see if the installation is valid by opening a python command line and importing cv2: `import cv2`. If no errors were thrown, OpenCV with Python has successfully been installed.

