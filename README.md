# Project - Self-Healing Docker Infrastructure on AWS

## Introduction

This project implements a multi-layer self-healing Docker infrastructure on AWS that automatically recovers from container crashes, Docker restarts, and EC2 system failures to ensure high availability.

## Requirements

- AWS Account (EC2 + CloudWatch)
- Linux EC2 Instance
- Docker Installed
- Security Group (Port 80 Open)
- Basic Knowledge of Linux & Docker

## Steps of Deployments

### Step1 - Launch EC2 Instance
- Launch Amazon Linux EC2
- Allow ports 22 (SSH) and 80 (HTTP)

![self1](./images/self-1.png)

![self2](./images/self-2.png)

Here, we have successfully launched our ec2-instance.

### Step2 - Taking access of ssh and installing docker

![self3](./images/self-%203.png)

![self4](./images/self-%204.png)

Now, here we have successfully installed docker on our terminal.

### Step3 - Creating simple app 

Inside EC2:

mkdir app

cd app


Create file:

vim app.py


![self5](./images/self-%205.png)

![self6](./images/self-%206.png)

### Step4 - Creating Dockerfile

vim Dockerfile

![self7](./images/self-%207.png)

![self8](./images/self-%208.png)

### Step5 - Building Docker Image

By using this below command:

    docker build -t selfhealing-app .

![self9](./images/self-%209.png)

here, we have created one docker image successfully.

### Step6 - Run Container With Auto Restart

![self10](./images/self-%2010.png)

### Step7 - Check In Browser

You will see output like:

Self-Healing App Running!

![self11](./images/self-%2011.png)

Now, we are testing our project in a real environment.

### Step8 - Enable EC2 Auto Recovery

We will configure AWS to automatically recover EC2 if hardware fails.

Now, here we are creating alarm to set alert.

![self12](./images/self-%2012.png)

![self13](./images/self-%2013.png)

here we have successfully created alarm.

### Step9 - Verify Full Recovery Flow (final testing)

here we will test complete system behavior.

Test 1 — Reboot EC2

If container is running automatically then,

This will proves that:

Docker restart policy + EC2 boot recovery works.

Test 2 — Check Alarm Status

If it shows ok then → system is monitoring properly.

Then, after rebooting our instance and taking access of ssh it will show like this:

![self15](./images/self-%2015.png)

And at last, the alarm which we have created will show like this:

![self14](./images/self-%2014.png)

## How This Project Works

### Problem:

If the application container crashes or the EC2 instance becomes unhealthy, the application may go down and become unavailable.

### Solution:

This project solves the problem using multiple recovery layers:

Docker Restart Policy (--restart always)  --> 
Automatically restarts the container if it crashes.

Docker Health Checks -->  Continuously monitors the application inside the container to ensure it is running properly.

CloudWatch Monitoring --> 
Tracks the EC2 system health status.

EC2 Auto-Recovery -->
If AWS detects a system or hardware failure, CloudWatch automatically recovers the EC2 instance.

As a result, the system can recover automatically from both application-level and infrastructure-level failures without manual intervention.

## Conclusion



This project successfully implements a self-healing Docker infrastructure on AWS that automatically recovers from container failures and EC2 system issues. By combining Docker restart policies with CloudWatch auto-recovery, the system ensures high availability and resilience with minimal manual intervention.
