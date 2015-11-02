 

***
# Jamtaba2's user guide

Welcome to Jamtaba.

JAMTABA is a software that allows anyone with a computer and an internet connection to be able to play music online in REAL TIME with other all around the world.

What does JamTaba mean?

Quick history :

JamTaba development was started in Brazil by Elieser A. de Jesus and ... the first Brazil inhabitants were Indians.

In the language of some Indians the word “oca” means house, and the word ”taba” means a group/bundle of houses.

- ![](https://cloud.githubusercontent.com/assets/1283808/10865968/f6e9262e-801d-11e5-8347-f74f0a8d65df.png)

In JamTaba you can choose between several rooms/homes to jam,

- ![](https://cloud.githubusercontent.com/assets/15310433/10872724/b4040904-80e6-11e5-936b-7528bb48ee41.jpg)

So you can think that you are in a taba (group of houses/rooms) dedicated to jam sessions,

And thus you entered in a ... ?

JamTaba !

As simple as that !

This user guide is meant to help you to configure Jamtaba and use it " as you want to " .  
Jamtaba is highly configurable , so let's start by having a look to the different parts
that you will be able to configure or tweak .

***

- ![](https://cloud.githubusercontent.com/assets/15310433/10872788/53e24bf6-80e8-11e5-8ada-ab7330352d80.jpg)

In this section you will learn what’s in the primary screen of Jamtaba. It’s important you know how each control is named so you can communicate with others in the same language. Green textbox mean you can click. Red textbox means you can drag.

- ![](https://cloud.githubusercontent.com/assets/15310433/10872538/c0eb27f0-80e2-11e5-9e98-1e81b534dfb7.jpg)

***
- ![](https://cloud.githubusercontent.com/assets/15310433/10872873/13dbe72c-80ea-11e5-9eff-41eb5b78ea4e.jpg) 

In this section you will learn what’s in the primary screen of Jamtaba. It’s important you know how each control is named so you can comunicate with others in the same language. Green textbox mean you can click. Red textbox means you can drag.

Once you click the ENTER button Jamtaba will ask is to type a name for others to identify you while you play.

- ![](https://cloud.githubusercontent.com/assets/15310433/10872876/1aa25226-80ea-11e5-9b6b-01b41c1366ac.jpg)

Now you’re ready to play. The following image shows inside the JAM ROOM once you join. Jamtaba changes to the following screen. Here you can see the other players in detail.

- ![](https://cloud.githubusercontent.com/assets/15310433/10872902/920d2e6c-80ea-11e5-8efb-0939eca6e73b.jpg)


***
- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **Jammin' in a ninjam room**  
*DEV note " Here we can explain the ninjam interval concept, it's not real time, etc." Elieser*

Jammin' in a ninjam room is a unique experience .  
It would be hard to explain it better than the author of this concept , so i invite you to read the page
in the cockos web site that describe it pretty well :  http://www.cockos.com/ninjam/  
But i can extract from this page the minimum required to prepare your brain : 
>...Since the inherent latency of the Internet prevents true realtime synchronization of the jam, and playing with latency is weird (and often uncomfortable), NINJAM provides a solution by making latency (and the weirdness) much longer.

>Latency in NINJAM is measured in measures, and that's what makes it interesting.

>The NINJAM client records and streams synchronized intervals of music between participants. Just as the interval finishes recording, it begins playing on everyone else's client. So when you play through an interval, you're playing along with the previous interval of everybody else, and they're playing along with your previous interval. If this sounds pretty bizarre, it sort of is, until you get used to it, then it becomes pretty natural. In many ways, it can be more forgiving than a normal jam, because mistakes propagate differently.


***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **Adjusting your input level**

***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **Don't worry, controls are local**
   Explain the mix faders and pan are local, users can mix locally without affect the other

***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **Chatting**
      1. Some chat tips? 
      2. Jamtaba can translate the chat messages, a cool feature!
***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **Recording Multi-tracks**

***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **Create more channels and subchannels**

***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) **VST plugin**
1. How use more channels in VST plugin. Multi channel routing in DAWs is trick for some users.

***

- ![](https://cloud.githubusercontent.com/assets/1283808/10866252/ba25f984-8026-11e5-86bb-a9a2b0205d2e.jpg) 
**TROUBLESHOOTING**

Even if Jamtaba was very well coded ( ^^ ), it is possible that sometimes it crashes .   
To be able to understand and fix the crash , we have made a tool to log the
events that occured in a session .   
If you get stuck , you will perhaps contact us , and our answer will be to ask you for the log .       
So it is a good idea to learn how to use it right now !         
*-logging.ini*  
That tool is configurable by the way of a .ini file that you can manually edit .  
( Located for windows in C:\Documents and Settings\ **** \Local Settings\Application Data\Jamtaba 2 . )

![Jamtaba user folder](https://cloud.githubusercontent.com/assets/1283808/10864582/bf38ca0c-7ff2-11e5-8b74-8ccec94c95c0.png)

By default , the content of the file looks like this :   

![default logging.ini](https://cloud.githubusercontent.com/assets/1283808/10865089/0fa5cf40-8001-11e5-92ed-edf1f9df2e64.png) 

And the resulting log produced by Jamtaba looks like that : 
```
default.INFO:  Reading settings from  "C:/Documents and Settings/Salon/Local Settings/Application Data/Jamtaba 2/Jamtaba.json"  
default.INFO:  "Starting Jamtaba 2.0.4 Standalone (i386) running on Windows XP (i386)"  
```
Now , let's tweak a little bit ...   
We gonna set the jt.Audio=false to true .   
This is the new output produced by Jamtaba :  

```
default.INFO:  Reading settings from  "C:/Documents and Settings/Salon/Local Settings/Application Data/Jamtaba 2/Jamtaba.json"  
jt.Audio.INFO:  initializing portaudio...   
jt.Audio.INFO:  Starting portaudio driver using ASIO4ALL v2  as device.    
jt.Audio.INFO:  Starting portaudio driver using 512  as buffer size.    
jt.Audio.DEBUG:  using __WIN32 scpecific stream infos for inputs  in PortAudioDriver.cpp 202    
jt.Audio.DEBUG:  using __WIN32 scpecific stream infos for outputs  in PortAudioDriver.cpp 235    
jt.Audio.INFO:  Trying initialize portaudio using inputParams and samplerate= 44100     
jt.Audio.INFO:  portaudio driver started ok!      
default.INFO:  "Starting Jamtaba 2.0.4 Standalone (i386) running on Windows XP (i386)"      
jt.Audio.DEBUG:  releasing portaudio resources...  in PortAudioDriver.cpp 360     
jt.Audio.DEBUG:  closing portaudio stream  in PortAudioDriver.cpp 348     
jt.Audio.DEBUG:  portaudio terminated!  in PortAudioDriver.cpp 363      
jt.Audio.DEBUG:  Audio mixer destructor...  in AudioMixer.cpp 41     
jt.Audio.DEBUG:  Audio mixer destructor finished!  in AudioMixer.cpp 49    
jt.Audio.DEBUG:  destructor PortAudioDriver  in PortAudioDriver.cpp 122     
jt.Audio.DEBUG:  AudioDriver destructor.  in AudioDriver.cpp 66      
```
That kind of log would be very useful for our support team ( join us ! ^^ ) .   
Now you know the basics for debugging Jamtaba , you are an Advanced user !   
CONGRATULATION !

![](https://cloud.githubusercontent.com/assets/1283808/10866255/c9875120-8026-11e5-8192-e91297f1de41.jpg)
Jamtaba's Team