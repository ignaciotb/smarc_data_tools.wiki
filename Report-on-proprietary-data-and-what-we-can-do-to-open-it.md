This document outlines how far we have gotten in reading the data from MMT.

In order to understand the data, you might refer to this great description of different file formats: <http://www.marine-geo.org/tools/search/vocab.php?use_is_displayed=T&vocab=vocab_file_format_id>

Another great resource is the mbsystem open source software for reading and
converting between different formats for maritime sensor readings:
<http://www3.mbari.org/products/mbsystem/html/mbsystem.html>

This document is organized in the same way as the data, with sections for the
different folders. The content of the sections contain reports on the file
types contained and problems and solutions when opening them.

Camera calibration from NSP1 star pattern
=========================================

Images when running over the same piece of sea floor from different angles.
There are four different cameras capturing the scene from different positions on the ROV.

Camera_Calibration
------------------

No problem to open intrinsic calibration of e.g. Centre.xml, as seen below
```
<calibration><projection>frame</projection><width>4096</width><height>2304</height><f>6046.0612542163699</f><cx>-163.07608719980612</cx><cy>190.27778637493384</cy><b1>27.161189584832755</b1><b2>-72.978182798784445</b2><k1>0.30726683651149672</k1><k2>-0.031152743758562432</k2><k3>3.3542874051595963</k3><k4>-10.170829683049503</k4><p1>-0.0037770946485120296</p1><p2>0.0056563270086648892</p2><date>2017-10-18T15:52:52Z</date></calibration>
```

Flightlog_Photoscan
-------------------

No problem to open the flightlog_209F_calib.txt, giving us a sequence of images, such as:

```
image_D2017-07-25T11-13-36-871962Z_0.jpg 533157.402382805 6571939.06883917 -98.7035156304746 241.17 1.79279 -0.382402 0.4 0.4 0.4 1 1 30 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\PortBoom\PortBoom_Stills\PortBoom_0000\image_D2017-07-25T11-13-36-871962Z_0.jpg PortBoom
image_D2017-07-25T11-13-37-202343Z_1.jpg 533156.39471135 6571941.23117995 -97.64 241.098 1.82823 -0.385883 0.02 0.02 0.02 0.1 0.1 0.1 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\Centre\Centre_Stills\Centre_0000\image_D2017-07-25T11-13-37-202343Z_1.jpg Centre
image_D2017-07-25T11-13-37-204264Z_1.jpg 533156.800374372 6571940.49258829 -97.6267984510624 241.097 1.82843 -0.385787 0.02 0.02 0.02 0.1 0.1 0.1 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\Port\Port_Stills\Port_0000\image_D2017-07-25T11-13-37-204264Z_1.jpg Port
image_D2017-07-25T11-13-37-204457Z_1.jpg 533154.890163527 6571943.16943098 -98.5887609563477 241.097 1.82845 -0.385777 0.4 0.4 0.4 1 1 30 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\StarboardBoom\StarboardBoom_Stills\StarboardBoom_0000\image_D2017-07-25T11-13-37-204457Z_1.jpg StarboardBoom
image_D2017-07-25T11-13-37-205298Z_1.jpg 533157.209603867 6571938.96865946 -98.7072294530741 241.097 1.82853 -0.385735 0.4 0.4 0.4 1 1 30 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\PortBoom\PortBoom_Stills\PortBoom_0000\image_D2017-07-25T11-13-37-205298Z_1.jpg PortBoom
image_D2017-07-25T11-13-37-205902Z_1.jpg 533155.982491703 6571941.97007114 -97.5581013670296 241.097 1.82859 -0.385705 0.02 0.02 0.02 0.1 0.1 0.1 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\Starboard\Starboard_Stills\Starboard_0000\image_D2017-07-25T11-13-37-205902Z_1.jpg Starboard
image_D2017-07-25T11-13-37-535671Z_2.jpg 533156.2005974 6571941.13451515 -97.64 241.058 1.86313 -0.357649 0.02 0.02 0.02 0.1 0.1 0.1 1 calibration_run s:\300058-NSP1_SROV_trials\tests\Block209F_StarPattern_a\Centre\Centre_Stills\Centre_0000\image_D2017-07-25T11-13-37-535671Z_2.jpg Centre
```

It is a bit unclear what the different fields mean, I would guess something like this:
image name (including time stamp), latitude, longitude, geo, geo, geo, geo, ?, ?, ?, ?, ?, ?, ?, ?, trial name, image path, sensor name


Imagery
-------

This folder is empty.

Images
------

* Contains images for the different sensors: Centre, Port, PortBoom, Starboard, StarboardBoom
Structure of image name:
`image_D[year]-[month]-[day]T[hour]-[minute]-[second]-[microsecond]Z[?].jpg`

* For each image, also contains a georeferencing `.jgw` file., e.g.
```
-0.00046342874357779525
0.0008555938691881928
0.0008555938691881928
0.00046342874357779525
533194.4135765675
6571959.383654811
```
These correspond to (see https://en.wikipedia.org/wiki/World_file):
```
Line 1: A: pixel size in the x-direction in map units/pixel
Line 2: D: rotation about y-axis
Line 3: B: rotation about x-axis
Line 4: E: pixel size in the y-direction in map units, almost always negative[3]
Line 5: C: x-coordinate of the center of the upper left pixel
Line 6: F: y-coordinate of the center of the upper left pixel
```

Navigation
----------

`SROV_NSP1__2017072514362_10.log.xml` contains various information about the general setup.
We can not open the `.p2` navigation files. 


LegoBrick
=========

Images when looking around a known size concrete block. Again, there are cameras
mounted at four differernt positions.

SPRINT_Raw
----------

This contains binary files (`.bin`), it is impossible to open them without a specification.
Did I miss that?

Colour
------

Images only, with same structure as before:
`image_D[year]-[month]-[day]T[hour]-[minute]-[second]-[microsecond]Z[?].jpg`

MBES_SSS
========

Side scan and multibeam data collected outside of Iceland.

MBES_AccPoints
--------------

`0046-ASC_EM2040_B22_WGS84_MSL_Sound.xyz` is an ASCII file with each line corresponding to one 3d point of the stitched multibeam map

MBES_RAW
--------

`.sbd` files, such as `150614235323.SBD` are hard to read without a specification.
I'm not sure if the following, from `SBD_log.txt` are meant to provide us with a clue:
```
Start of line : 14.06.2015 23:53:23
               "$PIXSE,HSPOS_,235323.51,6025.542964,N,00442.643715,W,980.64,5.65,0.31,0.31,-0.00,0.13,30,V,405815.2,6700047.0,70.4309,0.3000,1461.9*12
"
               LineName : X:\2015\102046-ASC_UK_IC\Data\Bathy\Raw\NaviScan\B22\165DATA\150614235323.SBD
End of line   : 14.06.2015 23:55:25
               "$PIXSE,HSPOS_,235323.51,6025.542964,N,00442.643715,W,980.64,5.65,0.31,0.31,-0.00,0.13,30,V,405815.2,6700047.0,70.4309,0.3000,1461.9*12
"
```

SSS_Images
----------

`.png` images contain waterfall images from longer or shorter slices. Each image also has a
`.pgw` file containing something like the following, should be the same as the `.jgw` files above:
```
0.2
0
0
-0.2
426365.41954
6668629.5685
```

SSS_RAW
-------

This folder contains two different files.
The files `.jsf` can be read by mbsystem, but there seems to be a problem.
For a reference of the format, see
<https://www.edgetech.com/wp-content/uploads/2016/06/EdgeTech-JSF-DATA-FILE-Description-0004824_Rev_1.20.pdf>.

The files ending with `.xtf` can be read by both pyxtf and by mbsystem.
To install pyxtf, run the following commands.
```
https://github.com/oysstu/pyxtf
cd pyxtf
sudo python3 setup.py install
sudo apt-get install libffi-dev
sudo pip3 install cairocffi
```

By running the example code from the pyxtf package, we can produce the following image from the
raw side scan file:
![Generated waterfall image.](read_xtf_demo.png)

ATR_Data
========

Calibration data for side scan (and multibeam?). The vehicle runs over the same
target from different angles.

Contents
--------

* `.jsf` files from sidescan
* `.sbd` files from multibeam
* `.p2` files from inertial navigation system (<http://www.iogp.org/wp-content/uploads/2016/12/P2.pdf>)
* a few `.all` files from Kongsberg multibeam (can be opened by mbsystem)

Follow these commands to install mbsystem.
```
sudo add-apt-repository ppa:ubuntugis/ppa
sudo apt-get install mbsystem
```
Check all file formats supported by mbsystem by typing `mbformats`.
To convert e.g. an all file to a human readable format, use `mbcopy` similar
to the following.
```
mbcopy -F58/169 -I 0000_20171031_143217_IB.all -O 0000_20171031_143217_IB.txt
```
`-F58/169` specifies the from/to file format identifiers, as specified
in `mbformats`.

The resulting file looks something like the following.
```
#These data copied by program MBcopy version $Id: mbcopy.c 2272 2016-05-05 01:14:09Z caress $
#MB-system Version 5.5.2274
#Run by user <nbore> on cpu <nbore-beast> at <Wed Jan 24 11:05:05 2018>
#Control Parameters:
#  Input file:         0000_20171031_143217_IB.all
#  Input MBIO format:  58
#  Output file:        0000_20171031_143217_IB.txt
#  Output MBIO format: 169
#  Ping averaging:     1
#  Longitude flip:     0
#  Longitude bounds:   -360.000000 360.000000
#  Latitude bounds:    -90.000000 90.000000
#  Begin time:         1962 2 21 10 30 0 0
#  End time:           2062 2 21 10 30 0 0
#  Minimum speed:      0.000000
#  Time gap:           1.000000
# 
0.000000 0.000000 -22.99
0.000000 0.000000 -23.21
0.000000 0.000000 -23.00
0.000000 0.000000 -23.22
57.645462 11.666318 -23.02
57.645462 11.666318 -23.22
57.645461 11.666320 -23.00
57.645461 11.666320 -23.23
57.645461 11.666322 -23.00
57.645461 11.666322 -23.20
57.645460 11.666325 -23.01 
```

Summary
=======

This is a short summary of what we can open and what we need
in order to be able to open all data.

We can open files in this format:
---------------------------------

* `.xtf`, with pyxtf
* `.all`, with mbsystem
* `.png`, simply image
* `.pgw`, simply text
* `.jgw`, simply text
* `.xyz`, 3d points in ASCII format

We can not open the following files:
------------------------------------

* `.sbd`, multibeam (and sidescan?) from NaviScan SonarDisplay software
* `.jsf`, side scan from EdgeTech, could be possible to read, reference: <https://www.edgetech.com/wp-content/uploads/2016/06/EdgeTech-JSF-DATA-FILE-Description-0004824_Rev_1.20.pdf>
* `.bin`, positioning data (from Quinsy?), needs a specification
* `.p2`, positioning data following the UKOOA P2/94 standard, reference: <http://www.iogp.org/wp-content/uploads/2016/12/P2.pdf>

Other questions:
----------------

The layout of some of the flight logs is not clear.
E.g. in `flightlog_209F_calib.txt` as shown above, it is
not clear what the numbers following the position signify.

Another minor question is what the number following the
`Z_` in the image filenames signify (the last part before the extension).