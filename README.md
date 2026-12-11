# fasi_API
'''
Virtual Environment
1. Create a virtual environment:
   python -m venv env
2. Activate the virtual environment:
   - On Windows: env\Scripts\activate
   - On macOS/Linux: source env/bin/activate
3. Install FastAPI and Uvicorn:
    pip install fastapi uvicorn

Need of Virtual Environment

- Isolates project dependencies
- Avoids conflicts with system packages
- Makes it easier to manage and deploy projects

'''

'''
What is a fastapi?

FastAPI is a modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints. It is designed to be easy to use and to provide automatic interactive API documentation.

Http verbs
- GET: Retrieve data from the server
- POST: Send data to the server to create a resource
- PUT: Update an existing resource on the server
- DELETE: Remove a resource from the server
- PATCH: Partially update a resource on the server
'''

# Load books data from JSON file
import json
with open("books.json", "r") as f:
    BOOKS = json.load(f)

#i need to update the JSON file whenever a book is created, updated, or deleted
def save_books():
    with open("books.json", "w") as f:
        json.dump(BOOKS, f)



# step 1 Import FastAPI
from fastapi import FastAPI

# step 2 Create an instance of FastAPI
app = FastAPI()

# step 3 Define a route to get all books
@app.get("/books")
def get_books():
    return BOOKS

# step 4 Define a route to get a book by its ID
@app.get("/books/{book_id}")
def get_book(book_id: int):
    for book in BOOKS:
        if book["id"] == book_id:
            return book
    return {"error": "Book not found"}

# step 5 get books by category/genre
@app.get("/books/category/{genre}")
def get_books_by_genre(genre: str):
    result = []
    for book in BOOKS:
        if book["genre"].lower() == genre.lower():
            result.append(book)
    return result

# step 6 post a new book
from fastapi import Body

# POST to http://127.0.0.1:8000/books with a JSON body such as:
# {
#     "id": 7,
#     "title": "The Little Prince",
#     "author": "Antoine de Saint-Exupéry",
#     "year": 1943,
#     "genre": "Fiction"
# }
# In Swagger UI (/docs), choose POST /books, click "Try it out", enter the JSON, and execute.
@app.post("/books")
def create_book(book: dict = Body(...)):
    BOOKS.append(book)
    save_books()
    return book

'''
Assignment:
Create additional routes for updating and deleting books by their ID.
put and delete routes should be implemented.
'''
@app.put("/books/{book_id}")
def update_book(book_id: int, updated_book: dict = Body(...)):
    for index, book in enumerate(BOOKS):
        if book["id"] == book_id:
            BOOKS[index] = updated_book
            save_books()
            return updated_book
    return {"error": "Book not found"}
#how to use that in Swagger UI (/docs), choose PUT /books/{book_id} or DELETE /books/{book_id}, click "Try it out", enter the book ID and JSON body (for PUT), and execute.

@app.delete("/books/{book_id}")
def delete_book(book_id: int):
    for index, book in enumerate(BOOKS):
        if book["id"] == book_id:
            deleted_book = BOOKS.pop(index)
            save_books()    
            return deleted_book
    return {"error": "Book not found"}

'''
enable swagger UI for interactive API documentation
You can access it by navigating to http://127.0.0.1:8000/docs in your web browser after running the application.

'''

# to run ::: uvicorn O01_simple_api:app --reload  
# use uvicorn to run the FastAPI application

'''
Host and Run the FastAPI application

To run the FastAPI application, use the following command:
uvicorn Day5.O4FastApi.O01_simple_api:app --reload
'''
'''
What is uvicorn?

Uvicorn is a lightning-fast ASGI server implementation, using uvloop and httptools. 
It is used to run FastAPI applications and other ASGI-compatible web frameworks.

CGI : Common Gateway Interface (CGI).
ASGI : Asynchronous Server Gateway Interface (ASGI).

Examples of CGI:
- Traditional CGI scripts written in Perl or Python
- Executing shell scripts via a web server

Examples of ASGI:
- FastAPI applications
- Django Channels applications
- Starlette applications

Examples of ASGI Server:
- Uvicorn
- Daphne
- Hypercorn

'''


[{"id": 1, "title": "As You Like It", "author": "William Shakespeare", "year": 1623, "genre": "Comedy"}, {"id": 2, "title": "Ignited Minds", "author": "A. P. J. Abdul Kalam", "year": 2002, "genre": "Autobiography"}, {"id": 3, "title": "White Tiger", "author": "Aravind Adiga", "year": 2008, "genre": "Fiction"}, {"id": 4, "title": "My Experiments with Truth", "author": "Mahatma Gandhi", "year": 1927, "genre": "Autobiography"}, {"id": 5, "title": "Robinson Crusoe", "author": "Daniel Defoe", "year": 1719, "genre": "Adventure"}, {"id": 6, "title": "Malgudi Days", "author": "R. K. Narayan", "year": 1943, "genre": "Fiction"}]
