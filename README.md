# 📚 E-Book Management System

<div align="center">
  <strong>A Full-Stack Java Web Application for Book Trading & E-Commerce</strong>
  
  ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
  ![JSP](https://img.shields.io/badge/JSP-007396?style=for-the-badge&logo=java&logoColor=white)
  ![MySQL](https://img.shields.io/badge/MySQL-00758F?style=for-the-badge&logo=mysql&logoColor=white)
  ![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
  ![Tomcat](https://img.shields.io/badge/Tomcat-F8DC75?style=for-the-badge&logo=apache-tomcat&logoColor=black)
</div>

---

## 🎯 Project Overview

A comprehensive, production-ready **e-commerce platform** designed specifically for book trading and management. This full-stack application demonstrates proficiency in **enterprise-level Java development**, **MVC architecture**, and **database-driven web applications**.

The platform enables:
- 📖 Seamless book discovery and purchasing
- 🔄 Peer-to-peer book selling and trading
- 🛡️ Secure user authentication and role-based access
- 📊 Advanced admin dashboard for inventory management
- 🎯 Intuitive user experience with responsive design

---

## ✨ Core Features

### 👥 User Management
- **Authentication System**: Secure Sign Up, Sign In, and Password Management
- **User Profiles**: Complete profile management with order history tracking
- **Role-Based Access Control**: Separate user and admin dashboards with specific permissions
- **Address Management**: Multiple delivery address management for flexible ordering

### 📖 Book Management
- **Comprehensive Inventory**: Browse new, old, and recent books with advanced filtering
- **Full CRUD Operations**: Create, Read, Update, Delete books with image uploads
- **Book Categorization**: Organize books by category, price, and availability
- **Search & Filter**: Powerful search functionality with multiple filter options
- **Book Details**: Detailed information including ratings, reviews, and descriptions

### 🛒 E-Commerce Features
- **Shopping Cart**: Add/remove books with real-time cart updates
- **Order Processing**: Streamlined checkout with order confirmation
- **Order Tracking**: Users can view order history and status
- **Book Listing**: Users can list their old books for sale
- **Marketplace**: Buy, sell, and trade books in an integrated marketplace

### 🔐 Security Features
- **Password Encryption**: Secure password hashing and validation
- **SQL Injection Prevention**: Prepared statements and parameterized queries
- **Session Management**: Secure session handling with timeout mechanisms
- **Input Validation**: Server-side and client-side validation

### ⚡ Admin Features
- **Dashboard Analytics**: Overview of all orders and user activities
- **Inventory Management**: Add, edit, delete books with bulk operations
- **Order Management**: View all user orders with detailed breakdowns
- **User Management**: Monitor and manage user accounts
- **Book Analytics**: Track book performance and sales

---

## 🏗️ Technology Stack

### Backend Architecture
- **Language**: Java (Core Java, Servlet API 3.0+)
- **Framework**: Apache Tomcat 9.x
- **Build Tool**: Apache Maven 3.6+
- **Pattern**: Model-View-Controller (MVC) + DAO Pattern
- **Database**: MySQL 8.0+

### Frontend Technologies
- **View Layer**: JSP (Java Server Pages)
- **Markup**: HTML5
- **Styling**: CSS3, Bootstrap 4.x
- **Client-Side Validation**: JavaScript

### Database Design
- **RDBMS**: MySQL 8.0.25
- **Connector**: MySQL JDBC Driver 8.0.25
- **Schema**: Normalized database design with proper relationships
- **Queries**: Optimized SQL with proper indexing

### Code Organization (DAO Pattern)
```
com.
├── model/           # Data models and entity classes
├── dao/             # Data Access Object interfaces
├── daoImpl/          # DAO implementation classes
├── servlet/         # Request handlers and controllers
├── connection/      # Database connection management
└── admin/           # Admin-specific operations
```

---

## 🚀 Getting Started

### Prerequisites
```
- Java Development Kit (JDK) 7 or higher
- Apache Maven 3.6+
- MySQL Server 8.0+
- Apache Tomcat 9.x
- IDE: NetBeans / IntelliJ IDEA / Eclipse
```

### Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/ebook-store.git
   cd ebook-store
   ```

2. **Database Configuration**
   - Create MySQL database
   - Update connection credentials in `com/connection/DatabaseConnection.java`
   - Run database schema scripts

3. **Build with Maven**
   ```bash
   mvn clean install
   ```

4. **Deploy to Tomcat**
   ```bash
   mvn clean package
   # Copy generated WAR file to Tomcat webapps directory
   ```

5. **Access Application**
   ```
   http://localhost:8080/EBook-1.0-SNAPSHOT
   ```

### Default Credentials
- **Admin**: `admin@ebook.com` / `admin123`
- **User**: Create account via registration

---

## 📊 Database Schema Highlights

### Entity Relationships
- **Users** ↔ **Orders** (One-to-Many)
- **Users** ↔ **Books Listed** (One-to-Many)
- **Orders** ↔ **Order Items** (One-to-Many)
- **Books** ↔ **Categories** (Many-to-One)

### Key Tables
- `users` - User account and profile data
- `books` - Book inventory and metadata
- `orders` - Order transactions
- `order_items` - Order line items
- `addresses` - Delivery addresses

---

## 🎓 Technical Highlights & Learning Outcomes

### Design Patterns Implemented
✅ **Model-View-Controller (MVC)** - Clean separation of concerns  
✅ **Data Access Object (DAO)** - Abstracted database operations  
✅ **Singleton Pattern** - Database connection pooling  
✅ **Factory Pattern** - Object creation  

### Best Practices Demonstrated
✅ Proper exception handling and error management  
✅ Connection pooling and resource optimization  
✅ Normalized database design  
✅ Secure authentication mechanisms  
✅ Input validation and sanitization  
✅ Responsive and user-friendly UI/UX  

---

## 📸 Application Screenshots

### User Dashboard
| New Books | Recent Books | Old Books |
|-----------|-------------|----------|
| ![new-book_all_page](https://user-images.githubusercontent.com/60816519/158251638-7a8264d6-7a93-43fd-9a4a-b275b044a989.JPG) | ![recent_book_all_page](https://user-images.githubusercontent.com/60816519/158251654-7f253945-dc99-420e-a534-665633431211.JPG) | ![all_old_page](https://user-images.githubusercontent.com/60816519/158251591-086f7857-6c47-4f77-b8cd-cb4ef4ff9971.JPG) |

### User Features
| Homepage | Book Details | Checkout |
|----------|-------------|----------|
| ![user_home_page_1](https://user-images.githubusercontent.com/60816519/158251675-0813ef73-8e7c-4b17-b1b2-67002dcad474.JPG) | ![book-details-page](https://user-images.githubusercontent.com/60816519/158251601-0b9f1979-bddc-4528-8104-aa323d9058bd.JPG) | ![checkout_page](https://user-images.githubusercontent.com/60816519/158251605-ae5721fb-6fe0-4bd7-b8d2-2b1327a015df.JPG) |

### User Account Management
| Profile | Orders | Sell Books |
|---------|--------|-----------|
| ![user_profile_show_page](https://user-images.githubusercontent.com/60816519/158251694-ffc1e6d2-ee53-44d1-891c-ce3f540254ed.JPG) | ![user_order_page](https://user-images.githubusercontent.com/60816519/158251692-00cfa0e5-e6f2-4186-8753-952ad042338e.JPG) | ![user_sell_old_book](https://user-images.githubusercontent.com/60816519/158251700-0851b0a3-2f83-4c08-8f50-987ff3e2d9a7.JPG) |

### Admin Dashboard
| Add Books | Manage Books | View Orders |
|-----------|-------------|-------------|
| ![admin_add_book_page](https://user-images.githubusercontent.com/60816519/158251568-01825984-afd4-41d7-a774-ce12199b4a6c.JPG) | ![edit_book_pge](https://user-images.githubusercontent.com/60816519/158251611-4af28956-3dca-4a7a-b6cc-b71cc928e4e4.JPG) | ![admin_view_all_users_order_page](https://user-images.githubusercontent.com/60816519/158251579-2f0fe0d3-3b5e-410b-b737-c4215f379281.JPG) |

### Authentication & Support
| Login | Registration | Help Center |
|-------|-------------|------------|
| ![login_page](https://user-images.githubusercontent.com/60816519/158251623-5f265656-f6d3-4cfa-920d-69937aa9b438.JPG) | ![registration_page](https://user-images.githubusercontent.com/60816519/158251666-7d596a3f-731f-412a-8234-f1d1c4e5a939.JPG) | ![help_center](https://user-images.githubusercontent.com/60816519/158251615-3e8cfe92-73bb-42df-98e4-0e13da28d36b.JPG) |

---

## 💡 Key Implementation Details

### Servlet Architecture
- Request routing through centralized controller servlets
- Request parameters validation and processing
- Response handling with JSP rendering

### Database Connectivity
- Connection pooling for optimal resource utilization
- Prepared statements for SQL security
- Transaction management for data consistency

### Session Management
- User session tracking across requests
- Role-based access control
- Automatic session expiration

### Frontend Features
- Bootstrap responsive design
- Form validation (client & server-side)
- Dynamic content rendering with JSP tags
- Search and filter functionality

---

## 📈 Project Statistics

- **Total Java Classes**: 15+
- **Database Tables**: 8+
- **JSP Pages**: 25+
- **Lines of Code**: 5000+
- **Security Features**: 5+
- **User Management Features**: 10+

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 💬 Support & Contact

**Have questions or suggestions?**
- 📧 Email: patilyash1502@gmail.com
- 🐙 GitHub: [Yash Patil](https://github.com/yashpatil7017)

---

## 🙏 Acknowledgments

- Thanks to the Apache Tomcat and Maven communities
- Bootstrap team for the responsive framework
- MySQL documentation and community support

---

<div align="center">

### ⭐ If you found this project helpful, please give it a star!

Made with ❤️ by Yash 

</div>
