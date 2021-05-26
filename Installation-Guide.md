# Installation Guide

## Installation with Docker

- Our Dockerized project have to be builded, so docker must be installed.
- When building the image, all the dependencies will be installed hence there is no need to download and install anything other than Docker.
- For easy distribution in the future, a pre-built Docker image will be provided to the customer.
- Docker Desktop is available for [Windows](https://docs.docker.com/docker-for-windows/install/) and [MacOS](https://docs.docker.com/docker-for-mac/install/) for easy installation.
- To install Docker on Ubuntu, please follow these [steps.](https://docs.docker.com/engine/install/ubuntu/)

### To build and run our project with Docker, follow the steps below.
- Launch a linux terminal and run `cd /source/app/`
- Run `docker-compose -f docker-compose-dev.yml build`. This command will build 2 docker images and install dependencies.
- Run `docker-compose -f docker-compose-dev.yml up` to run the project.

Please note that the water quality data provided by the Ministry is also needed, and we're not able to distribute the data without their permission.

## Installation without Docker

Installation without Docker is not recommended, as interfacing the Django development server with the internet is not the securest way for the software to run. But if needed, steps to install is provided below.

### Installing and Running Backend

Steps to install and run the backend is as follows:
- Install [Python 3.8+](https://www.python.org/downloads/)
- Create a virtual environment and activate it. See detailed instructions [here](https://rasulkireev.com/django-venv/) [(archive link)](https://archive.is/V6ZG3). (This is optional if never installed Python libraries before)
- Launch a linux terminal and run `cd /source/backend/` to change the working directory to backend folder.
- Install the dependencies, listed in `requirements.txt`, by executing `pip install -r requirements.txt`.
- To run the server run `py manage.py runserver` command.

Please note that the water quality data provided by the Ministry is also needed, and we're not able to distribute the data without their permission.

### Installing and Running Frontend
Steps to install and run the frontend is as follows:
- Install [Node.JS](https://nodejs.org/en/)
- Launch a linux terminal and run `cd /source/frontend/` to change the working directory to frontend folder.
- Run `npm install` to install the dependencies.
- Run `npm start` to start frontend server.

Please note that the backend must also be running for the frontend to function correctly.