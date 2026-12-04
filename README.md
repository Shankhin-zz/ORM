# Ex01 Django ORM Web Application
## Date:02-12-2026

## AIM
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).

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
```models.py```
```
from django.db import models


class Restaurant(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name


class FoodItem(models.Model):
    name = models.CharField(max_length=100)
    restaurant = models.ForeignKey(Restaurant, on_delete=models.CASCADE)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    is_available = models.BooleanField(default=True)

    def __str__(self):
        return self.name


class Order(models.Model):
    customer_name = models.CharField(max_length=100)
    food_item = models.ForeignKey(FoodItem, on_delete=models.CASCADE)
    quantity = models.IntegerField(default=1)
    total_price = models.DecimalField(max_digits=8, decimal_places=2)

    def __str__(self):
        return f"{self.customer_name} - {self.food_item.name}"
```
```admin.py```
```from django.contrib import admin
from .models import Restaurant, FoodItem, Order


class RestaurantAdmin(admin.ModelAdmin):
    list_display = ("name",)


class FoodItemAdmin(admin.ModelAdmin):
    list_display = ("name", "restaurant", "price", "is_available")


class OrderAdmin(admin.ModelAdmin):
    list_display = ("customer_name", "food_item", "quantity", "total_price")


admin.site.register(Restaurant, RestaurantAdmin)
admin.site.register(FoodItem, FoodItemAdmin)
admin.site.register(Order, OrderAdmin)
```
## OUTPUT
<img width="1424" height="748" alt="image" src="https://github.com/user-attachments/assets/07955f94-b390-4c36-9277-07e0e2c2fc0d" />





## RESULT
Thus the program for creating car inventory database database using ORM hass been executed successfully
