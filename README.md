# extractSoundFile
change mp3 file into text

first at all, install reate labrary (openai-whisper)
install python first: link: https://www.python.org/downloads/
install library: pip install openai-whisper
then download ffmpeg (to read mp3 files), link: https://www.gyan.dev/ffmpeg/builds
	after download ffmpeg, extract them and add /bin directory to enviroment variable

to run, stay at .mp3 file that you want to change to text and run
	whisper "[name].mp3" --language vi --model small
	(you can replace "vi" into any language used in the .mp3 file)
after running, this app will give you .txt file.

have fun! good luck.