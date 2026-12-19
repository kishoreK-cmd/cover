# Ex.03 Book Front Cover Page Design
## Date:

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```

models.py

from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=100)
    description = models.TextField()
    cover_image = models.ImageField(upload_to='book_covers/')

    def __str__(self):
        return self.title


admins.py

from django.contrib import admin
from .models import Book

admin.site.register(Book)

## OUTPUT:

c:\Users\acer\OneDrive\Pictures\Screenshots\Screenshot 2026-12-19 081415.png

c:\Users\acer\OneDrive\Pictures\Screenshots\Screenshot 2026-12-19 081751.png


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
