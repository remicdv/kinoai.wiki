## Prerequisites

KinoAi work with Python3.7, Django (a python library to develop web server)

The main part of KinoAi is develop in Javascript.

The user interface is design with P5.js an opensource Javascript library designed for creative coding https://p5js.org/.

To interact with the server we use Jquery https://api.jquery.com/

You need to have ffmpeg install on your system https://www.ffmpeg.org/download.html

If you need to use the actor recognition system you have to install openpose on your system https://github.com/CMU-Perceptual-Computing-Lab/openpose

You have to define a variable OPP_BINARY which is the path to the openpose.bin binary by default ~/openpose/build/examples/openpose/openpose.bin and a variable MODEL_FOLDER which is the the path to the openpose model by default ~/openpose/models/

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