## Description

Flask web application is used to serve the results from MongoDB to the User Interface. The application is also responsible for serving up the static content of the website. 

## Setup

To start the application run

`python run.py`

The application starts by default on localhost and Port number 8080

## Project Structure

The flask web application follows an MVC architecture. 

All application related configs such as port number, MongoDB URI are stored in `config.py` and `run.py` is used to launch the application

Under `app/` folder, `__init__.py` is used to initialize the app and make the connection to the database. 

Under `app/controllers`, `books.py` has the necessary routes to access the books collection

## API's

**GET** `/books/<book_name>`

Description: API to fetch a list of books based on the search query. Returns an array of book titles with book id's

**GET** `/books/similarBooks/<book_id>`

Description: API to fetch similar books given a book_id. Return an array of books with title, description, author name, image URL and rating


