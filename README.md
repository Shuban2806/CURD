# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 5/12/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

```
urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('bookapp.urls')),
]
models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    roll_no = models.CharField(max_length=20, unique=True)
    email = models.EmailField()
    department = models.CharField(max_length=100)
    age = models.IntegerField()

    def __str__(self):
        return self.name
views.py
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def student_list(request):
    students = Student.objects.all()
    return render(request, 'bookapp/list.html', {'students': students})

def student_create(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            roll_no=request.POST['roll_no'],
            email=request.POST['email'],
            department=request.POST['department'],
            age=request.POST['age'],
        )
        return redirect('student_list')
    return render(request, 'bookapp/form.html', {'title': 'Add Student'})

def student_update(request, pk):
    student = get_object_or_404(Student, pk=pk)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.roll_no = request.POST['roll_no']
        student.email = request.POST['email']
        student.department = request.POST['department']
        student.age = request.POST['age']
        student.save()
        return redirect('student_list')
    return render(request, 'bookapp/form.html', {'student': student, 'title': 'Edit Student'})

def student_delete(request, pk):
    student = get_object_or_404(Student, pk=pk)
    if request.method == 'POST':
        student.delete()
        return redirect('student_list')
    return render(request, 'bookapp/confirm_delete.html', {'student': student})
```

## OUTPUT

<img width="932" height="606" alt="Screenshot 2026-12-05 201505" src="https://github.com/user-attachments/assets/a3affa0c-ca3b-4e66-ac78-b668e363ec56" />

<img width="950" height="452" alt="Screenshot 2026-12-05 201841" src="https://github.com/user-attachments/assets/92857479-1dad-47e6-a01f-51d28449a6b3" />

<img width="965" height="525" alt="Screenshot 2026-12-05 202529" src="https://github.com/user-attachments/assets/d094a587-0f52-47a2-9f8f-d545fac91147" />

<img width="942" height="682" alt="Screenshot 2026-12-05 202124" src="https://github.com/user-attachments/assets/453c1cd1-7e8f-4f0a-bde8-6762b7b2b9a5" />

<img width="952" height="450" alt="Screenshot 2026-12-05 202656" src="https://github.com/user-attachments/assets/6020e853-8b99-477e-8ecc-161c79581b4c" />

<img width="922" height="632" alt="Screenshot 2026-12-05 202637" src="https://github.com/user-attachments/assets/ce7c6066-e6f5-440e-a2e6-acc3c1a5e8f8" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


