FROM lscr.io/linuxserver/ffmpeg:latest

CMD ["-re", "-f", "lavfi", "-i", "testsrc=size=1280x720:rate=30", "-c:v", "libx264", "-preset", "ultrafast", "-tune", "zerolatency", "-bf", "0", "-pix_fmt", "yuv420p", "-profile:v", "baseline", "-f", "rtsp", "-rtsp_transport", "tcp", "rtsp://204.168.215.157:8554/rtsp-remote"]