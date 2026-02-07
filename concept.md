Architecture of the Application:-
==================================

We have different architectures for the applications like 1 tier app, 2 tier app, 3 tier app etc. But most of the times the applications are all three tier applications only.

                     Three-Tier Application
                     ======================

1- Frontened 
============
When we aopen app like Netflix, we see the User Interface, that is basically the frontened of the application. Frontened Developers are one who works on this. HTML CSS JAVASCRIPT REACTJS. These developers are also called as UI/UX Engineers.

2- Backend 
===========
This is the core of any application. In backened of any application again we have three layers, the first layer is the Web Components, which recieves the traffic and responsible for the communication with the server. Another layer which we called as Business Components which contains the main logic of the application or we can say the source code of the application and the third layer is Persistent Components, which is responsible to store the data and to retrieve the data. These are developed by the Backened developers using language like JJava, python, .Net, node Js, PHP etc. 

3- Database
===========
entire data of the applications, which is handled by the database engineers ex: Mysql, MongoDB, Oracle, postgres.


                     Monolithic Architecture
                     =======================

For any application we must have different categories or features ex:- Netflix we might have movies, documentories, comedies etc. Also for each feature we will be having the code in the backened. So we must take the code and deploy it on the server and with that server a database server or database will be connected, Now the problem is all my code iss onto a single server, if by any chance the server gets failed, the entire application will be down and if the database gets down the entire data will be gone. So in monolithic architecture there is a chance of single point of failure.

To overcome this we have something called as micro-service architecture.

                     Micro-Service Architecture
                     ==========================

In this type of the architecture we can deploy the different features of the application onto the different servers, like for feature 1 I have one server, for Feature 2 I have server2 and so on. Also each feature have a database server or database connected to it. So if suppose the problem comes with any of the feature i have to disturb only that server and other servers can run independently with no issues. But the problem will be this will increase the cost of the app because for every features we need server which is not cheap and will increases the cost of the application or project. Maintenance cost increase.

To overcome this we have the Docker in place.

                    Containerization
                    ================

We install the Docker on the Linux or Windows server after which the server  is called as Container Engine Server and the application that provides the containerization feature is Docker and on top of that container engine we have multiple containers and in each containers we have the applications and we can deploy the application in the container.

Why we need Docker
++++++++++++++++++
Suppose developers are working on the code, they complete it and the testing team has tested the code and the Developers have put the code on the Github repository now the Devops Eng. have to take the code and deploy it.

Let suppose the developer has developed the code but before sending it to the Testing Team he wants to test the code, so developer needs a server to test the functionality and the response of the code. Now the Devops Eng. duty is to create the environment and the infrastructure like servers tomcat etc and give it to the Developers and to the Testing Team so that they can work on their testing part but this can be time taking process and also the chance comes that their is mismatch in the application version. For example maybe in the Dev environment we have the Java as verion 17 but in the Test environment we have Java 21 and in Staging we have Java 24. To overcome this we have the Docker.

Using Docker we will prepare the environment that are required for our applications.

Docker is called as PaaS which uses the OS Level Virtualization.

Now how it works is once the developer completed the source code that is packed into a image called as Docker Image and we can share the Docker Image to different Team working on the same Project.

Docker Image is something which contains entire configuration related to that application on which developer worked.

Inside the Conmtainers, application will be deployed, By default the Container does not have the OS and without OS we can not install packages, hence we can not deploy the application. So for this purpose we use the images.

Inside Docker Image we will be having the OS and Packages, application binaries and manyt more which is needed to run the application. If suppose I need to deploy an application on a container I need to download the Docker image, and images contains the OS and the packages, from the Docker image we will create teh containers, and inside the container we will deploy the applications.

                    Docker Architecture
                    ===================

Docker Client
=============
Where we run the Docker commands. ex-- The server where docker is installed.

Docker Host 
===========
The command we run on teh Docker Client is interacting with the Docker Host and it is nothing but the server where we install the Docker. Inside the Docker Host we will be having the Docker Daemon and all the docker related commands will be interacting with the Docker daemon and it will process the instructions.

Docker Hub
==========
It is a place where we have all the Docker Images and we can pull or push the images as per our requirement. It is also called as Docker Registry.

Docker Workflow:-
+++++++++++++++++
We need to have a DockerFile, where we write all the configurations which is required to setup the application. It acts as a input to the docker. For each and every app we will create a docker file, with docker file we will create a docker image and than we will use that docker image to create a docker container.

Apart from Docker Hub, we can store the Docker Images into the Nexus Artifactory Location, Jfrog Artifactory or we can store in the ECR(Elastic Container Registry/Engine AWS).
########################################################################



                           PRACTICALS
                           ==========
root@Ansible-Controller:~# docker images ## Command to list the images available on the Docker Engine.

root@Ansible-Controller:~# docker ps ## Command to see the list of the containers.

root@Ansible-Controller:~# docker ps -a ## Command to see the list of running as well as stopped containers.


                                                                        






