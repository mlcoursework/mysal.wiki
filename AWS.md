Welcome to the mysal wiki!


Testing Wikis over just readme markdown files.

Let's see!

# AWS

+ [10-Minute Tutorials by Amazon](https://aws.amazon.com/getting-started/tutorials/)

## EC2
* [Sentdex - VPS with AWS EC2 and Python Intro to AWS](https://www.youtube.com/watch?v=Vm8ARd5SKLE)
* Check out! **==>** [Amazon AWS Tutorial #1: Cloud Sysadmin - Your First EC2 Instance](https://www.youtube.com/watch?v=Xs0g_ZEv2bw)
* Check out: EC2 + RDS in a project: [Setup Cloud-based Data Scraping for Free using AWS](https://medium.com/@raoshashank/free-cloud-based-data-scraping-using-aws-e111a950e6b5)
* Check out: [linux academy - Launching and Using an EC2 Instance](https://www.youtube.com/watch?v=BCM9aaaWvR0)



* Download to local computer (**haven't** tried any yet):
  * [SO](https://stackoverflow.com/questions/21861385/how-to-download-a-file-from-ec2-instance-to-local-computer)
  * [Angus - Transferring Files between your laptop and Amazon instance](http://angus.readthedocs.io/en/2014/amazon/transfer-files-between-instance.html)
  * [JuanFrans Github](https://github.com/juanfrans/notes/wiki/Copying-Files-Between-Local-Computer-and-Instance-(AWS))

## Lambda
* (check out:) [Introduction (Getting started with AWS Lambda, part 1)](https://www.youtube.com/watch?v=fSUEk6iMW88&list=PLzvRQMJ9HDiSQMe68cti8cupI0mzLk1Gc)



***

# Snippets

+ `pwd` - lets you know where are you now.
+ `nano new_file.txt` - creates a new file and opens it for editing. If file already exists - opens for editing.
+ `mkdir new_directory_name` - makes new directory.
+ `rm filename/directory name` - remove (delete) file/directory.
+ `EDITOR=nano crontab -e` - opens crontab for editing in nano.
+ `exit` (in CLI) - to exit the instance. Haven't tried yet.
+ `ls -a` - like `ls` but also shows hidden files/folders.
+ `cd` sends you to the home folder. `cd ~/foldername` allows you do easily go to a folder under home. [more](https://unix.stackexchange.com/questions/84615/difference-between-cd-and-cd).
+ `cd -` - go back one directory, not quite like `cd..` in windows cmd. More like 'the previous location you were at', with history kept only one step back. So if you 'cd -' from a subfolder to a main folder, doing 'cd -' again will, apparently, bring you back to the sub folder.
+ `touch filename` - the equivalent of creating or opening a file and saving it without any change to the file contents. e.g. 'touch spam.txt'. multiple files: 'touch spam.txt ham.txt parrot/dead.png'.