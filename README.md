# CRUD-Book-Management-System
# Exercise: Django MVT – CRUD Operations

**Title:** Book Management System

**Aim:** To develop a simple Book Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage book details. The application should allow users to add, view, update, and delete book records.

**Model Details:**

Create a `Book` model with the following fields:

1. `title` – CharField
2. `author` – CharField
3. `price` – IntegerField

**Tasks to Perform:**

1. Create a Django project and an application.
2. Define the `Book` model and perform database migrations.
3. Implement the Create operation to add new book details.
4. Implement the Read operation to display all books.
5. Implement the Update operation to modify a book's price.
6. Implement the Delete operation to remove a book record.
7. Configure URL routing and create the required HTML templates.
8. Test all CRUD operations in the browser.
9. code:
   
 models.py
   
 ```
from django.db import models


class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=100)
    price = models.IntegerField()

    def __str__(self):
        return self.title
```

CURD VIEW
```
from django.shortcuts import get_object_or_404, redirect, render
from django.core.exceptions import ValidationError

from .forms import BookForm
from .models import Book


def book_list(request):
    if request.method == 'POST':
        form = BookForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('book_list')
    else:
        form = BookForm()

    return render(request, 'books/book_list.html', {
        'form': form,
        'books': Book.objects.all(),
    })


def edit_price(request, book_id):
    book = get_object_or_404(Book, id=book_id)
    if request.method == 'POST':
        price = request.POST.get('price')
        try:
            book.price = int(price)
            book.full_clean()
            book.save(update_fields=['price'])
            return redirect('book_list')
        except (TypeError, ValueError, ValidationError):
            return render(request, 'books/edit_price.html', {
                'book': book,
                'error': 'Please enter a valid integer price.',
            })

    return render(request, 'books/edit_price.html', {'book': book})


def delete_book(request, book_id):
    book = get_object_or_404(Book, id=book_id)
    if request.method == 'POST':
        book.delete()
        return redirect('book_list')
    return render(request, 'books/delete_confirm.html', {'book': book})
```
template
```
from django.shortcuts import get_object_or_404, redirect, render
from django.core.exceptions import ValidationError

from .forms import BookForm
from .models import Book


def book_list(request):
    if request.method == 'POST':
        form = BookForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('book_list')
    else:
        form = BookForm()

    return render(request, 'books/book_list.html', {
        'form': form,
        'books': Book.objects.all(),
    })


def edit_price(request, book_id):
    book = get_object_or_404(Book, id=book_id)
    if request.method == 'POST':
        price = request.POST.get('price')
        try:
            book.price = int(price)
            book.full_clean()
            book.save(update_fields=['price'])
            return redirect('book_list')
        except (TypeError, ValueError, ValidationError):
            return render(request, 'books/edit_price.html', {
                'book': book,
                'error': 'Please enter a valid integer price.',
            })

    return render(request, 'books/edit_price.html', {'book': book})


def delete_book(request, book_id):
    book = get_object_or_404(Book, id=book_id)
    if request.method == 'POST':
        book.delete()
        return redirect('book_list')
    return render(request, 'books/delete_confirm.html', {'book': book})

```
CRUD test
```
from django.test import TestCase
from django.urls import reverse

from .models import Book


class BookCrudTests(TestCase):
    def test_create_read_update_and_delete_book(self):
        create_response = self.client.post(reverse('book_list'), {
            'title': 'Django Basics',
            'author': 'Ada',
            'price': 500,
        })
        self.assertRedirects(create_response, reverse('book_list'))

        book = Book.objects.get(title='Django Basics')
        list_response = self.client.get(reverse('book_list'))
        self.assertContains(list_response, 'Django Basics')

        update_response = self.client.post(
            reverse('edit_price', args=[book.id]),
            {'price': 650},
        )
        self.assertRedirects(update_response, reverse('book_list'))
        book.refresh_from_db()
        self.assertEqual(book.price, 650)

        delete_response = self.client.post(
            reverse('delete_book', args=[book.id])
        )
        self.assertRedirects(delete_response, reverse('book_list'))
        self.assertFalse(Book.objects.filter(id=book.id).exists())

```
**Expected Result:**



<img width="1158" height="720" alt="image" src="https://github.com/user-attachments/assets/d6bcb35c-de5e-41d0-8f24-446be5493798" />


A working Django MVT application that performs Create, Read, Update, and Delete operations on book records using Django ORM.
