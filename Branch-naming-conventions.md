## Branch naming conventions

Branch names should be easy to understand the purpose of the branch, who made it, and when it came from master. With this in mind, use the naming conventions below to keep communication clear.

### Master branch name
Master branch should just be master-version number. The version number should look like so: **buildWeek.Weekday.in-day-version**.


  * Build week: what number week it is in build season.


  * Weekday: What number day it is in that week


  * in-day-version: The master may have different versions in day (new features added to master). Usually you want to increase the number in bulk, so minor changes or bug fixes don't change this number.


    *Ex: I just uploaded the controller code, which is a big update, and today is 01/11/19. So the master branch would say **master-01.05.1**.


### Dev branch name: Project/file name - Author - Version number from master


* Project/file name: A short name or purpose of the project, like "vision" or "PIDtuning". If you're just working on one file, list the file like "robot.java" or "Pose2d"


* Author: your name or just the name of the person who made the branch


* Version number: The version number shows what version the branch was made off of master from


  *  Ex: The version number for today (1/11/19) would be 01.05.01. I make a branch for making PID, so the branch name would be PID-Dean-01.05.01.