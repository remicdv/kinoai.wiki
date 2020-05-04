## Prerequisites

KinoAi work with Python3.7, P5.js, Django (a python library to develop web server)

You need to have ffmpeg install on your system https://www.ffmpeg.org/download.html

If you need to use the actor recognition system you have to install openpose on your system https://github.com/CMU-Perceptual-Computing-Lab/openpose

You have to set 

## Installation guide on Linux/MacOS

Instructions for building 

Clone the repository.

Go to the repository.

`cd kinoai`

If necessary install virtualenv

`python3.7 -m pip install virtualenv`

Create a virtual environment to install the Python libraries required.

`python3.7 -m virtualenv kinoaienv`

Active the virtual environment.

`source kinoaienv/bin/activate`

Using pip install the required libraries with the requirements.txt file

`python3.7 -m pip install -r requirements.txt`

Create a Django superuser

`python3.7 manage.py createsuperuser`

Applies the data base migrations

`python3.7 manage.py migrate`

Run the django server

`python3.7 manage.py runserver`

Open your web browser and go to 127.0.0.1:8000

Connect to the application with your user account.

Create a project name example.

Copy the folder suspi of example_project/suspi to media/kino_app/data/example.