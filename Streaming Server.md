# Streaming server installation and configuration

## Streaming Server Introduction 

EasyDarwin Streaming Server (EasyDSS), is an open source Streaming Server Based on Apple's Darwin Streaming Server.  EasyDarwin allows you to send streaming media to clients across the Internet using the industry standard RTP and RTSP protocols.  The server can be used in live streaming and on-demand playback. EasyDarwin Streaming Server provides a high level of customizability and runs on a variety of platforms allowing you to manipulate the code to fit your needs.

## Installation

### 1. Clone EasyDarwin.

```
$: git clone https://github.com/EasyDarwin/EasyDarwin.git
```

	Note1: The local server commit used in this installation is 147fbff1ae6c7550c9946e157a0f83f2f9c031ba from October 19, 2014.
	Note2: The cloud server commit used in this installation is a245348d8b9b93ffbd8800acf0cf14f89744cd82 from July 8, 2015.

### 2. Build the code.

Go to the EasyDarwin folder and change permissions to Buildit to execute the file.  Then, execute the file and clean.
```
$: cd EasyDarwin/EasyDarwin
$: chmod +x Buildit
$: ./Buildit
$: chmod +x clean
$: ./clean
```
### 3. Generation of building
#### Generation of building before October 19, 2014
After building EasyDarwin, it will generates EasyDarwinDeploy folder and EasyDarwinDeploy.tar archive, it includes: 

1. EasyDarwin: the main project executable file;

2. streamingserver.xml (or easydarwin.xml): configuration file that can set some parameters of server;

3. Movies folder: this folder is used to play on-demand video. There’s media video named Demo.mp4 in Movies folder. The location of this folder is setted in streamingserver.xml file and defiend by “movie_folder”:
```
<PREF NAME="auto_restart" TYPE="Bool16">true</PREF>
<PREF NAME="break_on_assert" TYPE="Bool16">false</PREF>
<PREF NAME="bind_ip_addr" >0</PREF>
<PREF NAME="movie_folder" >Movies</PREF>
```

#### Generation of buildind after July 8, 2015
In EasyDarwin/WinNTSupport the file easydarwin.xml can be found. This file defines the configuration of the server.  One of the most important parameters is movie_folder, which is the folder used to play on-demand video.

Create the folder Movies that will contain the on-demand videos.
```
$: mkdir Movies
```

## Running the server

### 1. After compiling EasyDarwin, it will generate executable file EasyDarwin. Then, you can start it, using the command: 
```
$: sudo ./EasyDarwin -c ./WinNTSupport/easydarwin.xml &
or $: ./EasyDarwin -c ./WinNTSupport/easydarwin.xml -d
```
Note: The default RTSP port on linux is 554, and it needs root permission. The RTSP port can be changed in streamingserver.xml configuration file. 
We can add the parameters -S 5 to get statistics every 5 seconds

Note: if EasyDarwin returns 401 Unauthorized error, a. you can create a file named qtaccess under Movies folder, and add lines:

```
<Limit WRITE>require any-user</Limit>
<Limit READ>require any-user</Limit>
```

Or you can also change the source code: 

	QTSSModuleUtils.cpp line 999
	IPComponentStr IPComponentStr::sLocalIPCompStr("*.*.*.*");

Note: If you run EasyDarwin server in backstage (no -d parameter), when you use -c parameter, the configuration file path must be absolute path,  and the path defined in the configuration file should also be absolute path.


## Testing the Installation

The installation can be tested by streaming a demo video from a player like VLC.  Place a video in the Movies folder (Demo.mp4 in our example).  Then, start the EasyDarwin server and input the RTSP link "rtsp://[server_ip]:[rtsp_port]/Demo.mp4" in VLC player.

## Question and Answer

#### NOTE 1. 

PULL MODEL: Copy Demo.mp4 file into Movies folder; 

If you want to use other video files, which should be created a RTP hint track for streaming by some kinds of hint tools like MP4BOX, use command 
```
$: MP4Box -hint file.mp4
```
to hint your own video testing files;

then start EasyDarwin server. 

Now you can use VLC (or some kinds of players supporting streaming) player to send request to the server: 

rtsp://[server_ip]:[server:port]/[media_file_name].mp4 

#### NOTE 2. 

If you run EasyDarwin server in backstage (no -d parameter), when you use -c parameter, the streamingserver.xml path must be absolute path,  and the path defined in streamingserver.xml should also be absolute path, e.g., Pull mode configure device.xml file and Movies folder path: 

```
<MODULE NAME="QTSSOnDemandRelayModule">
    <PREF NAME="device_prefs_file" >/home/dan/videoStreaming/EasyDarwin/EasyDarwinDeploy/devices.xml</PREF>
</MODULE>
```
```
<PREF NAME="movie_folder" >/home/dan/videoStreaming/EasyDarwin/EasyDarwinDeploy/Movies</PREF>
```

#### NOTE 3. 

When you start push video streaming to your server, you may return 404 error from the server on SETUP command, the reason is that Darwin server cannot recognize the public IP address from live555, Darwin server doesn’t know it’s already in public IP environment.
use ```$: ip addr ``` to check the ip address.

Then use 
```
$: sudo ip addr add dev eth0 public_ip_address

```
to bind public ip address.




