I am assuming you are running Ubuntu with python installed. We are supporting Python 2.7 - 3.5

Prerequisite:
* sudo apt-get install build-essential libssl-dev libffi-dev python-dev python-tk

Steps to install and configure:
1) Clone the repo with command: git clone https://github.com/deepakkumar1984/ml-api.git
2) cd ml-api
3) sudo pip install -r requirements.txt
4) python runserver.py

If it's successful, it will show the URL which need to be used for the API calls
"Running on http://localhost:5555/ (Press CTRL+C to quit)"