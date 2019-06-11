## Description

[Flask](http://flask.pocoo.org/) web application is used to serve the results from MongoDB to the User Interface. The application is also responsible for serving up the static content of the website. All relevant flask files are stored under `thenextbestbook/flask`

[pymongo](https://api.mongodb.com/python/current/) library is used to connect to the MongoDB 

[pytest](https://docs.pytest.org/en/latest/) is used for test cases

[mongomock](https://github.com/mongomock/mongomock) is used to mock MongoDB object for test cases 



## Setup

To start the application run

```bash
python run.py
```

The application starts by default on localhost and Port number 8080

## Project Structure

* [`config.py`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/flask/config.py): All application related configs such as port number, MongoDB URI are stored in 

* [`run.py`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/flask/run.py): Used to initialize and launch the application

* [`app/__init__.py`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/flask/app/__init__.py): Used to create the app context and make the connection to the database. 

* [`app/controllers/books.py`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/flask/app/controllers/books.py): provides routes to access the books collection

* [`app/controllers/models/books.py`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/flask/app/controllers/models/books.py): executes the query on the collection and returns the result

* [`tests`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/flask/tests): contains the test cases for the flask application

## API's

**GET** `/books/<book_name>`

Description: API to fetch a list of books based on the search query. Returns an array of book titles with book id's

**GET** `/books/similarBooks/<book_id>`

Description: API to fetch similar books given a book_id. Return an array of books with title, description, author name, image URL and rating

**GET** `/users/recommendedBooks/<user_id>`

Description: API to fetch recommended books for a given user_id. Returns an array of books with title, description, author name, image URL and rating


