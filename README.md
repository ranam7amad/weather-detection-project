import foobar

## Technologies Used

Python 3.13
Django 6.0
HTML / CSS / JavaScript
OpenWeather API
Bootstrap


## Project Structure

weather_project/
│
├── manage.py
├── requirements.txt
│
├── weather_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   ├── wsgi.py
│
├── weather/
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   │   └── weather/
│   │       └── home.html
│   ├── migrations/
│   └── apps.py
│
└── venv/

## How the Project Works (Workflow)

The user opens the home page /.
The user enters the city name in the search input.
JavaScript sends a request to the backend endpoint

Django View:
Receives the city name from the request.
Sends a request to the OpenWeather API.
Returns the weather data as a JSON response.

JavaScript:
Receives the JSON response from the backend.
Extracts the required data.
Displays the weather information in the UI.

## API Used

OpenWeather API

Example Request:

https://api.openweathermap.org/data/2.5/weather?q=Cairo&appid=API_KEY&units=metric

## How to Run the Project

1️⃣ open the project
git clone <repo-url>
cd weather_project

2️⃣ Create Virtual Environment
python -m venv venv

3️⃣ Activate Virtual Environment

Windows (PowerShell):

venv\Scripts\activate

4️⃣ Install Requirements
pip install -r requirements.txt

5️⃣ Run Migrations
python manage.py migrate

6️⃣ Run Server
python manage.py runserver

7️⃣ Open Browser
http://127.0.0.1:8000/


## Common Issues & Fixes

Showing undefined in UI

the name of fields in JS don't match the Json 



## Future Improvements

modify the UI and adding more features.
more advanced error handling


## Author

## Rana
## Weather App using Django & OpenWeather API