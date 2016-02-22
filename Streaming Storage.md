# Media Streaming Storage Manual

## On server side:
```
/* Do it by yourself
Downlaod Live555 Media Streaming package or just install openRTSP: go live/testProgs folder, 
Copy the openRTSP to movie/ folder
*/
```

In EasyDarwin Streaming Server, it includes live555 module!!! (if no, download by yourself from <http://www.live555.com/liveMedia/> and put it under EasyDarwin folder)
```
1.So go to live555 folder, compile this module; 
2.Go to testProgs folder, compile openRTSP tool;
3.There you go, you can use openRTSP to save stream into a file!
(Detail configuration and build information, see <http://www.live555.com/liveMedia/>)
```
```
$ cd live555
$ genMakefiles linux (if no execute permission, do 'chmod +x genMakefiles' to add)
$ cd testProgs
$ make openRTSP
```
use the command to save the stream [audio/video]
```
$./openRTSP -D 3 -B 10000000 -b 10000000 -4 -w 640 -h 480 -f 24 -Q -d 60 -P 300 rtsp://129.128.184.46:8554/live.sdp
```
Parameter note:
```
./openRTSP [-p <startPortNum>] [-r|-q|-4|-i] [-a|-v] [-V] [-d <duration>] [-D <max-inter-packet-gap-time> [-c] [-S <offset>] [-n] [-O] [-t|-T <http-port>] [-u <username> <password>] [-s <initial-seek-time>]|[-U <absolute-seek-time>] [-z <scale>] [-g user-agent] [-k <username-for-REGISTER> <password-for-REGISTER>] [-P <interval-in-seconds>] [-K] [-w <width> -h <height>] [-f <frames-per-second>] [-y] [-H] [-Q [<measurement-interval>]] [-F <filename-prefix>] [-b <file-sink-buffer-size>] [-B <input-socket-buffer-size>] [-I <input-interface-ip-address>] [-m] [<url>|-R [<port-num>]] (or ./openRTSP -o [-V] <url>)
```
## On the Kaleidoscope Client side:

Teh function is defined in ```MultiRoom.java``` class, named ```storeMediaStream(String room)```. The video storage configuration was configured in the code. This streaming storage function is called in ```VideoStreamingFragment.java``` class: ```mRoom.storeMediaStream(room)```.

