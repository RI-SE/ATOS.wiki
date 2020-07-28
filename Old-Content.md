# poti
Make sure that the system has the correct locale, such that float numbers are defined with '.'
If not the right locale, do
```sh 
sudo update-locale LC_NUMERIC="en_GB.UTF-8"
```
Proceed to build the application
```sh
cd poti
mkdir build && cd build
gcc -I../inc/ ../src/nmea2etsi.c ../src/poti_byte.c -o poti
```
Now you are able to run the program through
```sh
./poti
```

# Compile and run RTKLIB
```sh
cd rtklib/app
chmod 755 makeall.sh
./makeall.sh
cp chronos/rtklib_conf/original/* rtklib/app/rtkrcv/gcc/
```
```sh
Attach a GNSS receiver to one of the USB ports of the computer
Check which serial port it gets (e.g. ttyUSB0 or ttyACM3) using dmesg command
Modify the corresponding config file (skytraq or ubx) to reflect the assigned port in inpstr1-path
If SP's base station is used:   inpstr2-path       =hener:rcb1l@www.igs-ip.net:80/SPT00:
                                ant2-postype       =xyz        # (0:llh,1:xyz,2:single,3:posfile,4:rinexhead,5:rtcm)
				  ant2-pos1          =3328984.527 # (deg|m)
				  ant2-pos2          =761910.265  # (deg|m)
				  ant2-pos3          =5369033.689 # (m|m)
 If Asta's base station is used, connect modem via serial cable to usb port, check assigned serial port using dmesg command
 Modify the corresponding config file (skytraq or ubx) to reflect the assigned port in inpstr2-path
				  inpstr2-path       =ttyUSB0:9600:8:n:1  
                                 ant2-postype       =rtcm        # (0:llh,1:xyz,2:single,3:posfile,4:rinexhead,5:rtcm)
				  #ant2-pos1         =3328984.527 # (deg|m)
				  #ant2-pos2         =761910.265  # (deg|m)
				  #ant2-pos3         =5369033.689 # (m|m)
```
```sh
cd rtklib/app/rtkrcv/gcc/
./rtkrcv -o rover_ubx_m8t.conf -s
```
Useful commands in rtkrcv (0.1 is the update frequency) all commands are terminated by ctrl-c:
```sh
status 0.1       to check solution status
satellite 0.1    to check satellite data
stream 0.1       to check data streams
shutdown         to exit rtkrcv
```
# Compile and run RTKLIB Explorer
Make sure user is in dialout group (need to logout/login to make effect): sudo adduser [user] dialout
```sh
cd rtklibexplorer/app
make
cp chronos/rtklib_conf/explorer/* rtklibexplorer/app/rtkrcv/gcc/
```
```sh
Attach a GNSS receiver to one of the USB ports of the computer
Check which serial port it gets (e.g. ttyUSB0 or ttyACM3) using dmesg command
Modify the corresponding config file (skytraq or ubx) to reflect the assigned port in inpstr1-path
If SP's base station is used:   inpstr2-path       =hener:rcb1l@www.igs-ip.net:80/SPT00:
                                 ant2-postype       =xyz        # (0:llh,1:xyz,2:single,3:posfile,4:rinexhead,5:rtcm)
				  ant2-pos1          =3328984.527 # (deg|m)
				  ant2-pos2          =761910.265  # (deg|m)
				  ant2-pos3          =5369033.689 # (m|m)
If Asta's base station is used, connect modem via serial cable to usb port, check assigned serial port using dmesg command
Modify the corresponding config file (skytraq or ubx) to reflect the assigned port in inpstr2-path
				  inpstr2-path       =ttyUSB0:9600:8:n:1  
                                 ant2-postype       =rtcm        # (0:llh,1:xyz,2:single,3:posfile,4:rinexhead,5:rtcm)
				  #ant2-pos1         =3328984.527 # (deg|m)
				  #ant2-pos2         =761910.265  # (deg|m)
				  #ant2-pos3         =5369033.689 # (m|m)
```
```sh
cd rtklibexplorer/app/rtkrcv/gcc/
./rtkrcv -o rover_ubx_m8t.conf -s
```
Useful commands in rtkrcv (0.1 is the update frequency) all commands are terminated by ctrl-c:
 status 0.1       to check solution status
 satellite 0.1    to check satellite data
 stream 0.1       to check data streams
 shutdown         to exit rtkrcv
