# Ex02 Django ORM Web Application
## Date: 03.12.2026
## Ref No: 26017412

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM

'''
admin.py

    from django.contrib import admin
    from .models import Zomato,ZomatoAdmin
    admin.site.register(Zomato,ZomatoAdmin)

model.py

    from django.db import models
    from django.contrib import admin
    class Zomato(models.Model):
        name=models.CharField()
        password=models.CharField(max_length=100)
        age=models.IntegerField()
        pincode=models.IntegerField()
        rating=models.FloatField()

    class ZomatoAdmin(admin.ModelAdmin):
        list_display=('name','password','age','pincode','rating')

## OUTPUT

<img width="1917" height="860" alt="Screenshot 2026-12-01 200037" src="https://github.com/user-attachments/assets/c5f97afc-bf61-472d-91bb-0d7cfdcace76" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
