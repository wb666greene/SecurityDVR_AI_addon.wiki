# The Demo System:

![Demo System](https://github.com/wb666greene/SecurityDVR_AI_addon/blob/master/IMG_20180530_083742251.jpg)

# Cellphone photo of system running on Pi3 AI Host:

![Running Demo](https://github.com/wb666greene/SecurityDVR_AI_addon/blob/master/IMG_20180530_083621055_BURST000_COVER.jpg)

The 300x300 window in the top left of the screen is the last image sent to the AI for processing.  It is a resized version of the most recent snapshot from MotioneyeOS via ftp.

The window below it is the MotioneyeOS live monitor shown in a Browser window.
The large window top right is the last positive detection from the AI.

If you look carefully you will see the live image is not image in small window, this is because only "motion" images are sent to the AI for processing and MotioneyeOS has a very good video motion detection system, especially when used indoors.  This greatly reduces the load on the AI subsystem letting one Movidius handle multiple cameras.

I've also run the demo system with two MotioneyeOS cameras, and my "real" system handles snapshots from nine FLIR/Lorex cameras.  One "trick" is that the node-red ftp server flow and MQTT transfer of the images to the AI python script automatically interleaves and buffers the frames to be analyzed.


# **AI Host** Software Installation

**Sorry, below this point is awful and probably useless at the moment, I'm struggling with the gitub formatting.**

1. Setup a Raspberry Pi3 (B+ preferred) with a Movidius Neural Compute Stick following these [instructions](https://www.pyimagesearch.com/2018/02/12/getting-started-with-the-intel-movidius-neural-compute-stick/).

* But here is the gist of what needs to be done based on my notes:

* > **// Modvius Neuro Compute Stick setup. On fresh Pi Raspbian Stretch install as root do:**

* > apt-get update || apt-get upgrade

* > apt-get install libusb-1.0-0-dev libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev protobuf-compiler libatlas-base-dev git automake byacc lsb-release cmake libgflags-dev libgoogle-glog-dev liblmdb-dev swig3.0 graphviz libxslt-dev libxml2-dev gfortran

* > **// then install python3 stuff:**

* > apt-get install python3-dev python-pip python3-pip python3-setuptools python3-markdown python3-pillow python3-yaml python3-pygraphviz python3-h5py python3-nose python3-lxml python3-matplotlib python3-numpy python3-protobuf python3-dateutil python3-skimage python3-scipy python3-six python3-networkx python-opencv

* > **// then install python modules:**

* > pip install imutils

* > pip install "picamera[array]"

* > pip install paho-mqtt

* > **// exit root and download and install NCS SDK:**

* > mkdir workspace
* > cd workspace

* > git clone https://github.com/movidius/ncsdk

* > git clone https://github.com/movidius/ncappzoo

* > cd ~/workspace/ncsdk/api/src

* > make

* > sudo make install

* > **// test it:**

* > // make sure the NCS sick is plugged it!

* > cd ~/workspace/ncappzoo/apps/hello_ncs_py

* > make run

* > // should return:

*  Hello NCS! Device opened normally

*  Goodbye NCS! Device closed normally.

*  NCS device working.

* (Sorry I haven't got the hang of github formatting)

`// mosquitto MQTT broker and commandline tools (save typing by installing the -dev of a library`
`// which also gets the library and saves you needing to add the -dev package later)`
`sudo apt-get install mosquitto-dev mosquitto-clients`
`//`
`// test the installation with these commands:`
`pi@noirOne:~ $ mosquitto_sub -h localhost -t test &`
`[1] 1114`
`pi@noirOne:~ $ mosquitto_pub -h localhost -t test -m "testing 1 2 3 ..."`
`testing 1 2 3 ...`
`pi@noirOne:~ $ fg %1`
`mosquitto_sub -h localhost -t test`
`^C`
`pi@noirOne:~ $ `

(I can't make heads or tails of what is going to become of my text between the Write tab and the Preview tab. I'm done for now!)


2. Download the sample code from this [real-time tutorial](https://www.pyimagesearch.com/2018/02/19/real-time-object-detection-on-the-raspberry-pi-with-the-movidius-ncs/) to get the complied Movidius graph.  (It'd be nice if I could get permission to redistribute this graph file here to make things simpler)

3. Download my AI_detection.py script [AI_detect.py](https://github.com/wb666greene/SecurityDVR_AI_addon/blob/master/AI_detection.py) and place it in the same sub-directory as the Movidius sample script and graph directory.

4. Start node-red and configure to run on startup on the **AI Host**.  A good starting point for node-red is: [node-red cookbook](https://cookbook.nodered.org/)

5. Install node-red-contrib-ftp-server This can be done from node-red running in your browser using the "Manage Pallet" menu selection or with npm as described here: [npmjs.](https://www.npmjs.com/package/node-red-contrib-ftp-server)

6. Download and install my ftpToMovidius.formatted.json from here.  Open it in a text editor and copy the entire contents to the clipboard.

7. Connect to the node-red web server on the AI host from any Chrom, Chromium, or Firefox browser, use port 1880, i.e.connect:  http://AI_HOST_IP:1880  Once the page loads use the drop-down menu and choose Import->Clipboard and past in the json file from the clipboard into the dialog that pops up and press one of the import buttons.  Then you should see the graph of the flow (which is the visual representation of the node-red nodejs program).

8. Double click the node-red-contrib-ftp-server node and enter the username and password you've changed your Raspbian to after installation.  I set the ftp port to 31415.

  