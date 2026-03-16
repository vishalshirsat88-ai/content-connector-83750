
Content Connector

Content Connector is an AI-driven content connection and recommendation tool for marketers and writers.

Getting Started

1. Clone the repository
2. Install the dependencies by running `pip install -r requirements.txt`
3. Run the application using `gunicorn app:app --bind 0.0.0.0:$PORT`
4. Open a web browser and navigate to `http://localhost:5000`

Features

* User authentication
* Content recommendation
* Content connection

Database

The application uses a SQLite database to store user data.

Routes

* `/`: The landing page that explains the product.
* `/signup`: The signup endpoint that creates a new user.
* `/login`: The login endpoint that authenticates users.
* `/dashboard`: The dashboard route that displays the user's information.
