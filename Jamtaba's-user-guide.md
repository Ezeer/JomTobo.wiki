 

***
# Jamtaba2's user guide

Welcome to Jamtaba .  
That user guide is meant to help you to configure Jamtaba and use it " as you want to " .  
Jamtaba is highly configurable , so let's start by have a look to the different parts
that you will be able to tweak .

TODO : Make a list of parts

* PART 1

* PART 2

* PART 3

* PART 4

* PART 5

* PART 6

* PART 7

* **PART 8 : Troubleshooting**

Even if Jamtaba was very well coded ( ^^ ), it is possible that sometimes it crashes .   
To be able to understand and fix the crash , we have made a tool to log the
events that occured in a session .  
*-logging.ini*  
That tool is configurable by the way of a .ini file that you can manually edit .  
( Located for windows in C:\Documents and Settings\ **** \Local Settings\Application Data\Jamtaba 2 . )

![Jamtaba user folder](https://cloud.githubusercontent.com/assets/1283808/10864582/bf38ca0c-7ff2-11e5-8b74-8ccec94c95c0.png)

By default , the content of the file looks like this :   

![default logging.ini](https://cloud.githubusercontent.com/assets/1283808/10864608/e7cdd0c4-7ff3-11e5-9527-a14427b30f76.png)

And the resulting log produced by Jamtaba looks like that : 
>default.INFO:  Reading settings from  "C:/Documents and Settings/Salon/Local Settings/Application Data/Jamtaba 2/Jamtaba.json"  
default.INFO:  "Starting Jamtaba 2.0.4 Standalone (i386) running on Windows XP (i386)"  
default.WARNING:  QWaitCondition: Destroyed while threads are still waitingQWaitCondition::~QWaitCondition() qwaitcondition_win.cpp158

( At the time when i write this file , there is not a safe quit message displayed when the application quits )

