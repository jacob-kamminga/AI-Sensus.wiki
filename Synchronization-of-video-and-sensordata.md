Start times of video are parsed used ffmpeg. 
Timezone of camera is known.
Camera is linked to video file (user must select a camera that was used to shoot each video).
Timezone of camera is used to calculate UTC time from videofile.
All stored datetimes in databases are always UTC time.
When displaying video/sensordata, the timezone information of current camera (that belongs to video being played) is used to display actual time.

# Offset storage
Offsets are stored per day. The resolution of clockdrift is per day.