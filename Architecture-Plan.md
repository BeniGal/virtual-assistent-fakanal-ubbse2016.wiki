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
MongoDB will be used for storing data because it is JSON-friendly and NoSQL. It will be hosted on the same machine as the core and natural language modules. The core will use the Mongoose driver for Nodejs in order to communicate with the .

## Communication Diagram
![Architecture](https://s17.postimg.org/f15bh60xp/architecture.png)

## Component Diagram
![Components](https://s16.postimg.org/ar4he1mol/Components.png)

# Significant Decisions
It was needed to make some decisions in order to create the plan of the system, such as the followings:
* to use **Android** as the client and the front-end: it is easy to implement and a well-known platform
* to use **REST and JSON** as the main communication protocoll and request / response format
* to use **AWS EC2** as IaaS: we don't have physical servers and for a limited usage it is free
* to use **Nodejs** as the programming language of a core module: it is perfect for REST and JSON, the code is shorter then Java and also easy to implement and deploy
* to use **Python** as the programming language of a natural language module: it has already a good natural language library
* to use **MongoDB** as the database of the back-end application: JSON-friendly and NoSQL
* to use **external APIs** (from Google: voice, speech recognition and search APIs) in the core module: it is easier to use third-party services instead of building a lot of already implemented tools.