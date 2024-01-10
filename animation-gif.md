```
$ ffmpeg -i loz_demo.mov -s 640x412 -filter:v "setpts=0.2*PTS"  -pix_fmt rgb24 output.gif
```