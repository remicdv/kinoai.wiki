Installation guide.

Instructions for Building on Linux

Clone the repository.

Go to the repository.

`cd kinoai`

KinoAi work with Python3.7, P5.js, Django (a python library to develop web server)

You need to have ffmpeg install on your system

If necessary install virtualenv

`python3.7 -m pip install virtualenv`

Create a virtual environment to install the Python libraries required.

`python3.7 -m virtualenv kinoaienv`

Active the virtual environment.

`source kinoaienv/bin/activate`

Install the required libraries with the requirements.txt file

`python3.7 -m pip install -r requirements.txt`

Applies the data base migrations

`python3.7 manage.py migrate`

Run the server

`python3.7 manage.py runserver`

Open your web browser and go to 127.0.0.1:8000