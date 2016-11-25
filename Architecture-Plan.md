# Introduction
This page describes the architecture of the Virtual Assistant System. It is mostly for the developers of the system.

# Process Topology
As a system, the Virtual Assistant will have more processes deployed to different devices which will communicate with each other.
## Front-End
### Android Application
The only part of the front-end as a process will be an Android application. It will use the Retrofit library in order to make asynchronous REST calls to the back-end over the network.
## Back-End
The back-end will stay on a cloud-based server host.
### Core Module
The core of the back-end will be a Nodejs server application, making external REST calls to third-party APIs, communicating with the natural language module over REST calls and using a database connected with the suitable driver.
### Natural Language Module
The analysis of the questions and commands will be made with the natural language module written in Python as the programming language already has a library for text analysis. It will be deployed to the same host as the core module but when scaling it can be deployed on other machines as well. It will only listen to the calls of the core module.
### Database
MongoDB will be used for storing data because it is JSON-friendly and NoSQL. It will be hosted on the same machine as the core and natural language modules. The core will use the Mongoose driver for Nodejs for communication.

[[img/backend.png]]