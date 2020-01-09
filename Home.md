Welcome to the implementations-and-guides wiki!

# Installing OpenCV from source on Fedora 31

Why the sudden need? 
I have mostly used the OpenCV library as available from pip or by installing wheel until I required some more essential features that are not available from those pre built binaries. However the installation looking fairly simple can have a lot of issues if not done correctly and hence the reason for being so mnay questions on forums out there on the internet pertaining to the installation issues:

Let's begin :

Although it is always a best practice to create a virtual environment so as to keep your project dependencies sorted but skipping the step here. If you want to create one or know more about those you can visit [this link](https://docs.python.org/3/tutorial/venv.html) for more information .

* Clone `git clone https://github.com/opencv/opencv.git` the official [OpenCV repository](https://github.com/opencv/opencv) from Github to have the latest updated version for use. 

This will create a folder named opencv in your home directory.

* Some dependencies need to be taken care of before building OpenCV for use. These dependencies are **IMPORTANT** to facilitate the proper installation of opencv on the system and avoiding errors like `no module found` and etc even after having a successful install.

The must have dependenices : 
             
             * `dnf install cmake`
             * `dnf install python-devel numpy`
             * `dnf install gcc gcc-c++`
             * `dnf install make`

   * GTK support : 
             * `dnf install gtk2-devel`
             * `dnf install libdc1394-devel`
             * `dnf install libv4l-devel`
             * `dnf install ffmpeg-devel`
             * `dnf install gstreamer-plugins-base-devel`

