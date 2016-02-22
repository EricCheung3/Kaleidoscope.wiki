# Set up for Experiment on SAVI/Cybera Cloud.

# Environment Setup

### Create a large instance on SAVI/Cybera Cloud as a Server: 
```
On the server, install Openfire, EasyDarwin and LAMP server.
```
### Create medium instances on SAVI/Cybera Cloud as Receiver simulation devices:
```
Install vlc streaming player, and create testing script file:
$sudo apt-get update
$sudo apt-get install vlc screen
$touch load_script.sh
```
then copy the following code to load_script.sh and save it. 
```
# Parameters:
# 1 - Number of sessions
# 2 - Base name of the video
# Example: bash load_gen.sh 3 Demo

# In each VM:
# sudo apt-get update;
# sudo apt-get install -y vlc;
# mkdir ~/vlc-logs
# cd ~/vlc-logs

NUM_VIDEOS=5
NUM_SESSIONS=$1
VIDEO_NAME=$2
CURDATE=$(date +%s)

for ((i=1; i<=$NUM_SESSIONS; i++)); do
	VIDEO_NUMBER=$(( ( RANDOM % NUM_VIDEOS )  + 1 ))
        # this is an on-demand video testing used to test envrionment (server / client) is OK
	screen -d -m vlc --intf dummy rtsp://162.246.156.33:554/${VIDEO_NAME}${VIDEO_NUMBER}.mp4 -vvv --file-logging --logfile=vlc-log${CURDATE}_${i}.txt
	# Real testing, uncomment this code
        # sending request to streaming server to request streaming data
        # server_ip, _port should be your server things and streaming_name.sdp is your streaming file name
        # Example: rtsp://162.246.156.33:554/roomlive.sdp
	#screen -d -m vlc --intf dummy rtsp://server_ip:server_port/streaming_name.sdp -vvv --file-logging --logfile=vlc-log${CURDATE}_${i}.txt
	
done
```

For more details of Cloud setting, please contact Diego Serrano Suarez (serranos{@}ualberta.ca} 

Download the wiki ```
$ git clone https://EricCHeung-admin@bitbucket.org/EricCHeung-admin/kaleidoscope.git/wiki
```



