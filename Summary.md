# CatFeeder

## Introduction
This code is used to control the cat feeder for Gigi. It is made to complete the following tasks:
* recieve an email with a specific subject
* turn the motor to feed the cat
* take a picture of the food dispensed
* send the picture in an email back to the original sender

CatFeeder draws from 3 sources: servoTest, gmailWrapper, and CatCam

## servoTest

servoTest contains 2 functions:
* Regular feeding (to be done 2-3 times a day)
* A snack, for when we want to reward Gigi for being a good cat
It uses the RPi GPIOs to move a servo motor (using pin 18 at 50Hz)

## gmailWrapper

gmailWrapper creates a GmailWrapper class with functions drawing on IMAPClient and Smtplib to receive and send emails

## CatCam

CatCam's main function is to take a picture of the food and save it to the raspberry pi

