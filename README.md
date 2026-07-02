# 📚 Bookstore Shopping Cart API

A RESTful web service built with **Spring Boot** that manages shopping cart functionality for an online bookstore. This project demonstrates a clean architecture implementation with JPA, MySQL database, and RESTful API design.

## 🚀 Features

- **Shopping Cart Management**: Add, remove, and view items in user shopping carts
- **Cart Calculations**: Calculate subtotal prices for cart items
- **RESTful API**: Clean and intuitive REST endpoints
- **Database Integration**: MySQL database with JPA/Hibernate
- **Spring Boot 3.1.6**: Built on the latest Spring Boot framework
- **Java 17**: Modern Java features and performance improvements

## 🛠️ Technology Stack

- **Framework**: Spring Boot 3.1.6
- **Language**: Java 17
- **Database**: MySQL
- **ORM**: Spring Data JPA / Hibernate
- **Build Tool**: Maven
- **Architecture**: RESTful API

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Java 17** or higher
- **Maven 3.6+**
- **MySQL 8.0+** (running on port 3300 by default)
- **Git** (for cloning the repository)

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/engr-muhammad-mansoor/bookstore-.git
cd bookstore-
```

### 2. Database Setup

1. Create a MySQL database named `myappdb`:
```sql
CREATE DATABASE myappdb;
```

2. Update database credentials in `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3300/myappdb?useSSL=false&serverTimezone=UTC
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 3. Build the Project

```bash
mvn clean install
```

### 4. Run the Application

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## 📡 API Endpoints

### Test Endpoint
- **GET** `/test`
  - Test endpoint to verify the application is running
  - **Response**: `"Test endpoint is working!"`

### Shopping Cart Endpoints

#### Get Cart Subtotal
- **GET** `/api/cart/subtotal?userId={userId}`
  - Calculate and return the total price of all items in the user's cart
  - **Parameters**:
    - `userId` (Long, required): The ID of the user
  - **Response**: `Double` - Subtotal amount

#### Add Book to Cart
- **POST** `/api/cart/add?userId={userId}&bookId={bookId}`
  - Add a book to the user's shopping cart
  - **Parameters**:
    - `userId` (Long, required): The ID of the user
    - `bookId` (Long, required): The ID of the book to add
  - **Response**: `200 OK`

#### Get Books in Cart
- **GET** `/api/cart/list?userId={userId}`
  - Retrieve all books in the user's shopping cart
  - **Parameters**:
    - `userId` (Long, required): The ID of the user
  - **Response**: `List<Book>` - Array of book objects

#### Remove Book from Cart
- **DELETE** `/api/cart/delete?userId={userId}&bookId={bookId}`
  - Remove a book from the user's shopping cart
  - **Parameters**:
    - `userId` (Long, required): The ID of the user
    - `bookId` (Long, required): The ID of the book to remove
  - **Response**: `200 OK`

## 📁 Project Structure

```
bookstore/
├── src/
│   ├── main/
│   │   ├── java/com/example/bookstore/
│   │   │   ├── controller/          # REST Controllers
│   │   │   │   ├── ShoppingCartController.java
│   │   │   │   └── TestController.java
│   │   │   ├── model/               # JPA Entities
│   │   │   │   ├── Book.java
│   │   │   │   ├── CartItem.java
│   │   │   │   └── User.java
│   │   │   ├── repository/          # Data Access Layer
│   │   │   │   ├── BookRepository.java
│   │   │   │   ├── CartRepository.java
│   │   │   │   └── UserRepository.java
│   │   │   ├── service/             # Business Logic Layer
│   │   │   │   └── CartService.java
│   │   │   └── SProjectApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── static/
│   │       └── templates/
│   └── test/                        # Test Files
├── pom.xml                          # Maven Configuration
└── README.md
```

## 🗄️ Database Schema

The application uses three main tables:

### Book Table
- `id` (Long, Primary Key)
- `title` (String)
- `author` (String)
- `price` (Double)

### User Table
- `id` (Long, Primary Key)

### Cart_Item Table
- `id` (Long, Primary Key)
- `user_id` (Long, Foreign Key)
- `book_id` (Long, Foreign Key)

## 🔍 Example Usage

### Using cURL

**Test the application:**
```bash
curl http://localhost:8080/test
```

**Add a book to cart:**
```bash
curl -X POST "http://localhost:8080/api/cart/add?userId=1&bookId=1"
```

**Get cart subtotal:**
```bash
curl "http://localhost:8080/api/cart/subtotal?userId=1"
```

**List books in cart:**
```bash
curl "http://localhost:8080/api/cart/list?userId=1"
```

**Remove book from cart:**
```bash
curl -X DELETE "http://localhost:8080/api/cart/delete?userId=1&bookId=1"
```

## 🧪 Testing

Run tests using Maven:
```bash
mvn test
```

## 📝 Configuration

Key configuration in `application.properties`:
- Database connection settings
- JPA/Hibernate configuration
- SQL logging (enabled for debugging)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**M. Mansoor**
- GitHub: [@engr-muhammad-mansoor](https://github.com/engr-muhammad-mansoor)
- Email: muhammadmansoor417@gmail.com

## 🙏 Acknowledgments

- Spring Boot team for the amazing framework
- The open-source community

---

⭐ If you find this project helpful, please consider giving it a star!

