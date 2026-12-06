# Online Food Delivery System – UML Class Diagram

## 1. Introduction

This project focuses on the design and modeling of an Online Food Delivery System using UML (Unified Modeling Language).

The system represents an online platform where customers can browse restaurants, select food items, place orders, make payments, and receive food deliveries.

The main purpose of this project is to demonstrate object-oriented analysis and design through a UML Class Diagram.

## 2. Project Objectives

- Design a detailed UML Class Diagram.
- Identify the main classes of an online food delivery system.
- Define attributes and methods for each class.
- Establish relationships between system components.
- Understand object-oriented programming concepts.
- Model a real-world food delivery application.

## 3. Main Classes

The system consists of 11 main classes:

| Class | Description |
|---|---|
| Customer | Manages customer information and orders. |
| Restaurant | Manages restaurant details and menus. |
| Food | Represents individual food products. |
| Category | Organizes food items into categories. |
| Order | Manages customer orders. |
| OrderItem | Represents individual items within an order. |
| DeliveryPartner | Handles food delivery operations. |
| Payment | Manages payment transactions. |
| Address | Stores customer delivery addresses. |
| Review | Stores customer ratings and comments. |
| OnlineFoodDeliverySystem | Represents the main system management component. |

## 4. System Relationships

The UML diagram illustrates the relationships between the classes:

- A customer can place multiple orders.
- A restaurant can offer multiple food items.
- Food items belong to specific categories.
- An order contains one or more order items.
- Each order item represents a selected food product.
- An order can have a payment.
- An order can be assigned to a delivery partner.
- Customers can have multiple delivery addresses.
- Customers can write reviews for restaurants.

## 5. Object-Oriented Concepts

This project demonstrates several important object-oriented design concepts:

**Encapsulation:** Classes contain their own attributes and methods.

**Association:** Different classes interact with each other through relationships.

**Aggregation:** A restaurant offers multiple food items.

**Composition:** An order consists of one or more order items.

**Dependency:** The main system component uses other classes to manage operations.

## 6. Tools Used

- UML (Unified Modeling Language)
- Mermaid.js
- GitHub
- Object-Oriented Analysis and Design (OOAD)

## 7. Project Scope

This repository focuses on UML-based system modeling and documentation rather than a fully implemented application.

The class diagram provides a conceptual structure that can be used as a foundation for future software development.

## 8. Reference

An existing Online Food Delivery System project was reviewed to understand typical food ordering workflows and system components.

Reference Repository:
https://github.com/NikashLamsal/Online-Food-Delivery-System

## 9. Conclusion

This project demonstrates how UML Class Diagrams can be used to analyze and design an online food delivery platform.

It provides an overview of the system architecture, its main components, and the relationships between them.

---

**Project Type:** Academic UML Modeling Project

**Subject:** Object-Oriented Analysis and Design

## 10. UML Class Diagram

The following diagram represents the complete system architecture.

```mermaid

classDiagram
    direction TB

    class Customer {
        -int customerId
        -String name
        -String email
        -String phone
        +register()
        +login()
        +updateProfile()
        +placeOrder()
        +viewOrderHistory()
        +writeReview()
    }

    class Restaurant {
        -int restaurantId
        -String name
        -String address
        -String phone
        -double rating
        -boolean isOpen
        +addFood()
        +removeFood()
        +updateMenu()
        +acceptOrder()
        +updateOrderStatus()
    }

    class Food {
        -int foodId
        -String name
        -String description
        -double price
        -boolean isAvailable
        +updatePrice()
        +updateAvailability()
        +getFoodDetails()
    }

    class Category {
        -int categoryId
        -String categoryName
        -String description
        +addCategory()
        +updateCategory()
        +removeCategory()
    }

    class Order {
        -int orderId
        -Date orderDate
        -String status
        -double totalAmount
        +createOrder()
        +calculateTotal()
        +cancelOrder()
        +updateStatus()
        +trackOrder()
    }

    class OrderItem {
        -int orderItemId
        -int quantity
        -double unitPrice
        +calculateSubtotal()
        +updateQuantity()
    }

    class DeliveryPartner {
        -int partnerId
        -String name
        -String phone
        -boolean isAvailable
        +acceptDelivery()
        +deliverOrder()
        +updateAvailability()
    }

    class Payment {
        -int paymentId
        -double amount
        -String paymentMethod
        -String paymentStatus
        -Date paymentDate
        +processPayment()
        +refundPayment()
        +verifyPayment()
    }

    class Address {
        -int addressId
        -String street
        -String city
        -String postalCode
        -String country
        +addAddress()
        +updateAddress()
        +deleteAddress()
    }

    class Review {
        -int reviewId
        -int rating
        -String comment
        -Date reviewDate
        +submitReview()
        +updateReview()
        +deleteReview()
    }

    class OnlineFoodDeliverySystem {
        +main()
        +manageCustomers()
        +manageRestaurants()
        +manageOrders()
        +managePayments()
        +manageDeliveries()
    }

    Customer "1" --> "0..*" Order : places
    Customer "1" --> "0..*" Address : owns
    Customer "1" --> "0..*" Review : writes

    Restaurant "1" o-- "0..*" Food : offers
    Category "1" --> "0..*" Food : categorizes
    Restaurant "1" --> "0..*" Order : receives

    Order "1" *-- "1..*" OrderItem : contains
    Food "1" --> "0..*" OrderItem : selected as

    Order "1" --> "0..1" Payment : has
    Order "0..*" --> "0..1" DeliveryPartner : assigned to
    Order "0..*" --> "1" Address : delivered to

    Restaurant "1" --> "0..*" Review : receives

    OnlineFoodDeliverySystem ..> Customer : manages
    OnlineFoodDeliverySystem ..> Restaurant : manages
    OnlineFoodDeliverySystem ..> Order : manages
    OnlineFoodDeliverySystem ..> Payment : processes
```

