# 🏠 Home Rental Management System

A web-based Home Rental Management System developed using PHP and MySQL to simplify the process of managing rental properties, tenants, and rental-related activities.

## 📌 About the Project

Finding and managing rental properties can sometimes be a time-consuming process for both property owners and tenants. This project aims to make that process easier through a centralized web-based platform.

The Home Rental Management System allows users to explore available rental properties and manage property-related information. It also provides an organized way to handle user accounts, property details, and rental management activities.

The main objective of this project is to provide a simple, user-friendly, and efficient platform for managing rental properties.

## ✨ Key Features

- **User Authentication:** Secure login and registration functionality.
- **Property Management:** Manage and organize rental property information.
- **Property Listings:** Display available rental properties.
- **User Management:** Handle user accounts and related information.
- **Database Integration:** Store and manage application data using MySQL.
- **Email Functionality:** Includes mail-related functionality for application communication.
- **Organized Interface:** Simple web interface for easier navigation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Database management |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Client-side functionality |
| Apache | Local web server |
| XAMPP | Local development environment |

## 📂 Project Structure

```text
home-rental/
│
├── app/           # Application components
├── assets/        # CSS, JavaScript and other assets
├── auth/          # Authentication-related files
├── config/        # Application configuration
├── database/      # Database files
├── imgs/          # Images used in the application
├── include/       # Common reusable components
├── mail/          # Email functionality
│
├── index.php      # Main entry point
└── installation.txt
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

**1. Install the required software**

- Download and install [XAMPP](https://www.apachefriends.org/).
- Make sure PHP and MySQL are available.

**2. Clone the repository**

```bash
git clone https://github.com/shivamyelnare/home-rental.git
```

**3. Move the project**

Copy the project folder into the XAMPP `htdocs` directory.

**4. Start the server**

Open XAMPP Control Panel and start:
- Apache
- MySQL

**5. Configure the database**

- Open phpMyAdmin at `http://localhost/phpmyadmin`.
- Create the required database.
- Import the SQL file provided in the `database` folder, if available.
- Update the database connection settings in the `config` folder.

**6. Run the application**

Open your browser and visit:

```text
http://localhost/home-rental/
```

## 🎯 Project Objectives

- Simplify rental property management.
- Provide an organized platform for property-related information.
- Improve the accessibility of rental listings.
- Understand practical implementation of PHP and MySQL in web development.
- Apply database management and backend development concepts to a real-world application.

## 🚀 Future Improvements

Some improvements that could make the system more powerful include:

- Advanced property search and filtering.
- Online rental booking functionality.
- Payment gateway integration.
- Property image galleries.
- Admin analytics dashboard.
- Responsive design for mobile devices.
- Improved security and role-based access control.

## 👨‍💻 Developer

**Shivam Yelnare**

B.Tech Computer Science and Engineering

Interested in Data Science, Data Analytics, and Software Development.

- GitHub: [@shivamyelnare](https://github.com/shivamyelnare)

## 📄 License

This project is developed for educational and learning purposes. Please check the repository for licensing and third-party component information before reuse.

---

⭐ If you find this project useful, consider giving the repository a star!
