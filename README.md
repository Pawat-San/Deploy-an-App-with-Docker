<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy an App with Docker

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eb)

**Author:** Pawat Aphirujvasu  
**Email:** pawat.aphi@gmail.com

---

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eb_c4df13c84)

---

## Introducing Today's Project!

### What is Docker?

Docker is a container easy to deploy web app or other
and it is useful because it so powerful tools I used Docker in this project to deploy my first web app for my personal proejct.

### One thing I didn't expect...

One thing I didn't expect in this project was I can do it and try to fix something issue happen to me and I believe i can do it

### This project took me...

This project took me approximately using 2.5 hours including demo time


---

## Understanding Containers and Docker

### Containers

Containers are tools for packaging application in a way that's easy for developer to run.
They are useful because it hlps developer/engineer working to a team together to share their work in a more efficient way.

A container image is template or blueprint for creating containers. Containers spwned or created from the same container image will behave in the same way which helps with developers in a team having a unified experinece when I running the same application.

### Docker

Docker is a platform for creating and managing containers. Docker make working with containers easy.
Docker Desktop is a software fore using with docker.

The Docker daemon is Engnine for docker that receives commands I send though clicent in  to docker desktop or text commands send in the terminal and actually create manage controls the containers.

---

## Running an Nginx Image

Nginx is a web server, which ais a program you use to run websites and web apps. if you want people to visit your site, you're going to need a web server to deliver you website's files to their browsers.

The command I ran to start a new container was docker run. I also setf flags -d -p 80:80 nginx, which means running container in the background -d and I matching port 80 in my host computer to the container port 80 -p 80:80.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eb_6245f5bb10)

---

## Creating a Custom Image

The Dockerfile is a set of instruction that tell Docker how to build my custom container image.

My Dockerfile tells Docker three things First my custom container image users the Ngnix cotainer image at its base. Then I Modifying this base replacing the dafault Ngnix welcome page with my own custom index.html

The command I used to build a custom image with my Dockerfile was docker build The '.' at the end of the command means that Docker can find the Dockerfile in the current directory i.e. the compute folder on my laptop.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eb_4c741d1913)

---

## Running My Custom Image

There was an error when I ran my custom image because I tried to map my port 80 with the new container port 80 but a running container was already using port 80.
I resolved this by stopping the running container so that I can start my new one container.

In this example, the container image is a the template for creating a new container running an Nginx server that servers my custom index.html file
the container is the actual software that running an Ngnix web server with those customisation.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eb_74b5c3d619)

---

## Elastic Beanstalk

Elastic Beanstalk is an AWS Service that helps with deploying application the cloud. It abstact awaay a lot of the work with setting up cloud infrastucture when deploying applications.

Deploying my custom image with Elastic Beanstalk took me 10 minutes. This includes the time it took to launch the Elastic Beantalk Application.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eb_26d5573b23)

---

## Deploying App Updates

To learn how to deploy app updates with Elastic Beanstalk, I updated my app by edit file index.html add logo on file .html 
I verfied those changes by open with browser.

My app updates didn't appear in the live environment immediately because I needed to update the deployment file before uploading and deploying my changes. I only had to update the index.html file, then click the 'Upload' button, and select the new ZIP file.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eb_5b7034684)

---

---
