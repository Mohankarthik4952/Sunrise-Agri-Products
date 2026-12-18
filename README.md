# 🌱 Sunrise Agri Products

### Full-Stack Agricultural Products Management & E-Commerce Platform

🌐 **Live Website:** https://sunriseagriproduct.in

**Sunrise Agri Products** is a real-world full-stack web application developed for my family's agricultural products business. The platform digitizes business operations by providing dedicated dashboards for customers, dealers, and administrators.

It simplifies agricultural product management, online ordering, dealer transactions, payment verification, invoice generation, and business management through a centralized web application.

**Project Status:** Live and Operational  
**Project Type:** Real-World Family Business Application  
**Development:** Full-Stack Web Development

---

## 1. Project Description

Sunrise Agri Products is a digital platform developed to modernize the operations of an agricultural products business.

The application provides three different user experiences:

- **Customer:** Browse agricultural products, place orders, make payments, and track transactions.
- **Dealer:** Purchase products in cases, manage orders, view invoices, and track outstanding payments.
- **Admin:** Manage products, customers, dealers, orders, sales, payments, invoices, and business operations.

The primary objective is to reduce manual business operations, improve order processing, maintain accurate financial records, and provide a convenient experience for customers and dealers.

**Important:** This is a working website developed for my family's actual business, not just a demonstration or academic project.

---

## 2. Features and Functionality

### 👨‍💼 Admin Dashboard

- Secure administrator login.
- Sales overview and business analytics.
- Monthly and annual sales tracking.
- Dealer outstanding payment management.
- Add, update, and delete agricultural products.
- Manage dealer and customer product visibility.
- Configure product prices, discounts, and GST.
- Manage customer and dealer orders.
- Approve customer and dealer payments.
- Generate and manage final invoices.
- Manage product returns and transactions.
- Upload business documents and terms and conditions.
- Manage business social media links.

### 🛒 Customer Dashboard

- Customer registration and login.
- Browse available agricultural products.
- View product details, pricing, and sizes.
- Select products based on agricultural land coverage.
- Add products to cart.
- Place online orders.
- Upload payment screenshots for verification.
- Track order and payment status.
- View order history and invoices.

### 🏪 Dealer Dashboard

- Dealer registration and login.
- Browse dealer-specific agricultural products.
- View dealer pricing and product details.
- Order products in cases.
- Add products to shopping cart.
- Pay Now and Pay Later ordering options.
- View order history and transaction details.
- Track outstanding payments.
- View dealer invoices.
- Access business documents and price lists.

### 🌐 Public Website

- Business homepage.
- Customer and dealer login and registration.
- Agricultural product information.
- Business contact and social media links.
- YouTube review videos.
- Responsive user interface.

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend build tool |
| JavaScript | Application logic |
| HTML5 | Page structure |
| CSS3 | Styling and responsive design |
| React Router | Application navigation |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB Atlas | Cloud database |
| Mongoose | Database modeling |
| Cloudinary | Product image management |
| Git | Version control |
| GitHub | Source management |
| Vercel | Frontend deployment |
| Render | Backend deployment |

---

## 4. Application Architecture

The application follows a client-server architecture with separate frontend and backend responsibilities.

### Architecture Diagram

```text
                   USERS
                     |
        ---------------------------
        |            |            |
     CUSTOMER      DEALER        ADMIN
        |            |            |
        ---------------------------
                     |
              REACT + VITE
                 FRONTEND
                     |
                REST APIs
                     |
              NODE.JS + EXPRESS
                  BACKEND
                     |
          -----------------------
          |          |          |
       MongoDB   Cloudinary   Business
       Atlas      Storage      Logic
          |          |          |
          -----------------------
                     |
             API RESPONSE
                     |
             REACT DASHBOARDS
```

### Architecture Explanation

**Frontend:** React.js provides the user interface and separate dashboards for customers, dealers, and administrators.

**Backend:** Node.js and Express.js handle authentication, API requests, product management, order processing, payment operations, and business logic.

**Database:** MongoDB Atlas stores application data, including users, products, orders, invoices, and transactions.

**Image Storage:** Cloudinary manages product image uploads and storage.

**Deployment:** Vercel hosts the frontend, while Render hosts the backend.

---

## 5. Setup and Installation Instructions

### Prerequisites

- Node.js
- npm
- Git
- MongoDB Atlas account
- Cloudinary account (for image management)

### Step 1: Clone the Source Repository

The production source code is maintained in a private GitHub repository.

Collaborators can request access using their GitHub username.

After receiving access, clone the repository:

```bash
git clone YOUR_PRIVATE_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd auth-website
```

### Step 3: Install Frontend Dependencies

From the frontend project directory:

```bash
npm install
```

### Step 4: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 5: Configure Environment Variables

Create a `.env` file in the backend directory.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Configure the frontend API URL in its `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

**Security Note:** Never upload `.env` files, database credentials, API secrets, or private authentication keys to a public repository.

---

## 6. Instructions to Run the Application

### Start the Backend Server

Open a terminal:

```bash
cd backend
npm run dev
```

Backend development server:

```text
http://localhost:5000
```

### Start the Frontend Application

Open another terminal in the frontend project directory:

```bash
npm run dev
```

Vite will display the local development URL, usually:

```text
http://localhost:5173
```

Open the URL in your browser to access the application.

**Note:** These instructions are for the private application source repository. This public repository contains project documentation and screenshots, not the complete application source code.

---

## 7. Screenshots and Live Demonstration

The following screenshots showcase the actual application interfaces.

### Public Website

![Public Website](<public page.png>)

### Login Page

![Login Page](<login page.png>)

### Customer Module

**Customer Login**

![Customer Login](<customer login page.png>)

**Customer Home Page**

![Customer Home](<customer home page.png>)

### Dealer Module

**Dealer Login**

![Dealer Login](<dealer login page.png>)

**Dealer Home Page**

![Dealer Home](<dealer home page.png>)

### Admin Module

**Admin Home Page**

![Admin Dashboard](<admin home page.png>)

### Live Application

🌐 **Visit Sunrise Agri Products:**

https://sunriseagriproduct.in

Explore the deployed website to experience the application.

---

## 8. AI Development Experience – Code0

During the development of Sunrise Agri Products, I explored AI-assisted software development using Code0.

I used AI as a development assistant to explore implementation approaches, generate ideas, solve technical challenges, improve application components, and accelerate development.

Instead of depending entirely on AI-generated code, I focused on understanding the generated solutions, integrating them into the existing application, testing functionality, and debugging issues.

### How I Used Code0

- Explored AI-assisted approaches for building React components.
- Improved frontend layouts and dashboard user interfaces.
- Explored backend API implementation and integration.
- Identified potential errors in application logic.
- Generated ideas for improving user experience and business automation.

AI-assisted development helped me explore alternative solutions and improve my problem-solving approach while building a real-world application.

---

## 9. Specific Tasks Where I Used Code0

Here are five interesting examples of AI-assisted development tasks during the project:

### 1. Smart Agricultural Product Quantity Calculator

Explored logic to calculate the required product quantity based on the customer's selected land area, product size, and acre coverage.

### 2. Automated Dealer Billing System

Explored billing calculations involving bottle quantities, case-based pricing, discounts, GST, and final invoice amounts.

### 3. Role-Based Authentication and Dashboard Navigation

Worked on implementation approaches for customer, dealer, and administrator authentication, including separate dashboard navigation and access control.

### 4. Payment Verification and Order Processing

Explored solutions for handling payment screenshot uploads, pending transactions, administrator approval, and automatic order status updates.

### 5. AI-Assisted Dashboard Optimization

Explored improvements to responsive dashboard layouts, mobile navigation, product displays, and user-friendly interfaces.

These activities demonstrate how AI-assisted development can help solve practical engineering challenges and improve the development workflow.

---

## 10. Deployment Information

The application is deployed and accessible online.

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| Image Storage | Cloudinary |

### Production Website

🌐 https://sunriseagriproduct.in

The website is developed to support the real operational requirements of my family's agricultural products business.

---

## 11. Source Code and Collaboration

The original production source code is maintained in a **private GitHub repository**.

This public repository is intended to showcase the project description, technologies, architecture, screenshots, and development experience.

Since Sunrise Agri Products is a working website developed for my family's business, the complete production source code is kept private.

### Interested in Collaboration?

Developers, recruiters, and anyone interested in understanding the implementation or collaborating on this project are welcome to connect.

If you would like to access the private source code, please share your **GitHub username (GitHub ID)**.

I can review your request and send a GitHub collaborator invitation where appropriate.

**GitHub Profile:** https://github.com/Mohankarthik4952

---

## 12. Future Enhancements

- Advanced business analytics and reporting.
- Improved inventory and stock management.
- Automated payment and order notifications.
- Enhanced mobile application experience.
- Additional business process automation.
- AI-assisted product recommendations.

---

## 13. Developer Information

**Developer:** Mohan Karthik Ghanta

**Email:** mohankarthikghanta9989@gmail.com

**Project Name:** Sunrise Agri Products

**Project Category:** Full-Stack Web Development

**Application Type:** Real-World Business Application

**Technologies:** React.js, Node.js, Express.js, MongoDB

**Live Website:** https://sunriseagriproduct.in

**GitHub:** https://github.com/Mohankarthik4952

---

⭐ If you find this project interesting, feel free to explore the repository and connect with me for collaboration opportunities.

**Built with technology to digitize and support a real-world family agricultural business.** 🌱
