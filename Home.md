### Welcome to the Talking Pepper wiki!

Talking Pepper was a student project in the AI-Lab, If you find it interesting, do the lab. 

The purpose of Talking pepper was to enable pepper to speak freely/ have smalltalk with you, to greet you, to give you some basic information like directions. Since repeatedly getting greeted by a robot could be annoying you should be able to customize how pepper should interact with you.

## Installation

Everything was tested on a Ubuntu 22.04 as well as Ubuntu 20.04.
To use this speech module for pepper you will need both a python2.7 and a python 3.10 installation on your system. 

`sudo apt install python2`

`sudo apt install python3`

The python 2 instance is used exclusively to communicate with the robot through pynaoqi. Pynaoqi can be downloaded at this address:
https://community-static.aldebaran.com/resources/2.5.10/Python%20SDK/pynaoqi-python2.7-2.5.7.1-linux64.tar.gz

A tutorial for a naoqi installation can be found here, this is for the non pepper version however.
http://wiki.ros.org/nao/Tutorials/Installation

To Install naoqi for pepper here are the necessary steps:

`mkdir ~/naoqi`

`cd ~/naoqi`

`wget https://community-static.aldebaran.com/resources/2.5.10/Python%20SDK/pynaoqi-python2.7-2.5.7.1-linux64.tar.gz`

`tar xzf naoqi-sdk-2.1.4.13-linux64.tar.gz`

`echo 'export PYTHONPATH=/home/USERNAME_HERE/naoqi/pynaoqi-python2.7-2.5.7.1-linux64/lib/python2.7/site-packages' >> ~/.bashrc`

At this point open a new console to have the correct pythonpath.

`echo $PYTHONPATH`
should now return 
/home/USERNAME/naoqi/pynaoqi-python2.7-2.5.7.1-linux64/lib/python2.7/site-packages:$PYTHONPATH

you can check the installation by using 
`python2`
`>>> from naoqi import ALProxy`

if this causes the importerror
ImportError: libpython2.7.so.1.0: cannot open shared object file: No such file or directory
you can install this using 
`sudo apt-get install libpython2.7`

`sudo apt-get install libatlas3-base`

The last python2 requirements are paramiko and scp
`python3 -m pip install paramiko`
`python3 -m pip install scp`


All other dependencies can be installed using pip. By default this should be installed for the main, python3 instance however this can be managed by using 
`python3 -m pip install MODULE`

required modules are in requirements.txt.

whisper needs to be installed using 
`pip install git+https://github.com/openai/whisper.git`

`sudo apt update && sudo apt install ffmpeg`


## Program Workflow
![Screenshot 2023-10-08 at 17-50-29 uml - uml pdf](https://github.com/HenrikTipp/Pepper_Speech/assets/147323798/3e3382c3-f79e-4313-9316-fcdb0ba47895)



The program is controlled by the Pepper_Speech class in [pepper_speech.py](https://github.com/HenrikTipp/Pepper_Speech/blob/main/speech-recognition/pepper_speech.py) which is the main file from which the programm can be executed. When started the user will be asked to provide an id, this would come from the facial recognition if combined.

Pepper_Speech initializes a [whisper](https://openai.com/research/whisper) speech recognition model in the speech recognition class which will be used to transcribe the audio files from the pepper robot into text. It also initializes a [persona](https://huggingface.co/af1tang/personaGPT?text=Hey+my+name+is+Julien%21+How+are+you%3F) language model in the Language_Model class. Lastly it initializes a basig sentiment analysis model from huggingface to determine when people respond positively or negatively to questions.
Through the Employee_Register class a list of known employees is also loaded with their preferences about how they should be addressed and how often pepper should greet them.
If the ID is known from that database an appropriate greeting is constructed in the Voiceline_Manager, otherwise a generic greeting is given. Any first time conversation partners are asked to customize their profile, where they can give their name, title and how often they wish to be greeted. After this or directly after the greeting on repeated conversations the system will enter smalltalk mode where a small language model will generate responses for anything a user may say. The user responses are analyzed for certain keywords like "customize" to customize the profile or "where is" to ask for directions. 
Current options from the side of the user are asking to customize the profile in which case the customization process is entered again, asking for directions in which case different responses are preprogrammed depending on the roomnumber asked and ending the conversation. From the side of the system a console input can be given to prompt it to ask for help with a door as a possible future integration with a navigation system.


## Limitations

1. Talking Pepper is not integrated with the facial recognition system and has to be controlled through the console where at least the ID must be provided. In the current setup it also terminates after one conversation and was not tested for long use with multiple or returning conversation partners.
2. Multiple Languages are poorly supported. All preprogrammed responses are in English and German but the speech recognition and language models are significantly worse if they are not used with English only. The sentiment analysis also does not correctly interpret german which could be helped with a simple keyword analysis to detect at least simple responses like "ja/nein".
3. The Language model is fairly small to work on laptops however this does not allow for relevant conversations and even simple exchanges often lead to poor responses and even loops.
4. The conversation history with the language model does not currently include anything said by the predefined text lines and is reset with each conversation.
5. The greeting phrases currently draw from a small set of sentence parts. A better language model may be able to do generate good greetings without predefined answers.
6. The directions given by the system are very simple, assume a constant location for the robot and are not currently accurate to the floor plan.
7. The speech recognition is not reliable with names. A solution may be to allow a user to write their name on the tablet on pepper instead of saying it or after pepper misunderstands them.
8. The tts voice of pepper could be replaced with a more modern ai tts and the audiofiles could be sent to pepper and played.
9. The voice recording currently records multiple sound segments and appends them, a constant stream could improve audio quality and responsiveness.
10. The audio recorded by pepper has a lot of background noise. Disabling peppers movement to prevent motor noises or filtering the audio may improve speech recognition.


## How to use

After installing the prerequisites, add all known employees to the csv and start the robot. If the Robots IP has changed it needs to be adjusted in [speech_recording.py](https://github.com/HenrikTipp/Pepper_Speech/blob/main/speech-recognition/speech_recording.py) and [text_to_speech.py](https://github.com/HenrikTipp/Pepper_Speech/blob/main/speech-recognition/text_to_speech.py). Otherwise just run [pepper_speech.py](https://github.com/HenrikTipp/Pepper_Speech/blob/main/speech-recognition/pepper_speech.py) and enter the ID of an employee or a new ID in the console and pepper should start talking with you.

