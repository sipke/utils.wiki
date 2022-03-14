Split file
----------

`ffmpeg -i inputfile.mp4 -ss 0:3:12 -t 0:30 -vcodec copy -acodec copy outputfile.mp4`

extract 30secs from 3min12 of file.