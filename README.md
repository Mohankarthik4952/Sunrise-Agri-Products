# 🌱 Sunrise Agri Products

### A Full-Stack Agricultural Products Management & E-Commerce Platform

**Sunrise Agri Products** is a real-world, full-stack web application developed for my family's agricultural products business. The platform is designed to simplify agricultural product management, customer and dealer interactions, online ordering, payment tracking, and business operations through a centralized digital system.

The application is deployed and currently accessible online.

🌐 **Live Website:** https://sunriseagriproduct.in

📌 **Project Type:** Family Business | Full-Stack Web Application | E-Commerce & Management System

---

## 1. Project Overview

Sunrise Agri Products is designed to digitize the day-to-day operations of an agricultural products business.

The platform provides separate interfaces for customers, dealers, and administrators. Each user has access to features based on their role.

The main objective is to reduce manual business operations, improve order management, provide transparent pricing, and make agricultural products easily accessible to customers and dealers.

This is not just a demo or academic project. It is a working website developed to support the actual operations of my family's business.

---

## 2. Features and Functionality

### 👨‍💼 Admin Dashboard
- Secure administrator authentication.
- Dashboard displaying sales and business statistics.
- Add, update, and delete agricultural products.
- Manage dealer and customer product visibility.
- Manage product prices, discounts, GST, and product sizes.
- View and manage customer and dealer orders.
- Track pending payments and outstanding balances.
- Manage payment approvals.
- Generate and manage invoices.
- Handle product returns and payment records.
- Upload business documents and terms and conditions.
- Manage social media links and business information.

### 🛒 Customer Dashboard
- Customer registration and secure login.
- Browse available agricultural products.
- View product descriptions, prices, and sizes.
- Select products based on agricultural land coverage.
- Add products to the cart.
- Place orders through online payment.
- Upload payment screenshots for verification.
- Track order and payment status.
- View order history and invoices.

### 🏪 Dealer Dashboard
- Dealer registration and authentication.
- Browse dealer-specific products and pricing.
- View product quantities and case-based pricing.
- Add products to the shopping cart.
- Place orders using Pay Now and Pay Later options.
- View order history and transaction details.
- Track outstanding payments.
- Access dealer invoices and business documents.
- Manage payment records.

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Frontend development and build tool |
| Node.js | Backend runtime environment |
| Express.js | REST API development |
| MongoDB Atlas | Cloud database |
| Mongoose | Database modeling and operations |
| JavaScript | Application logic |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive layouts |
| React Router | Frontend navigation |
| Cloudinary | Image storage and management |
| Git & GitHub | Version control and source management |
| Vercel | Frontend deployment |
| Render | Backend deployment |

---

## 4. Application Architecture

The application follows a client-server architecture.

### Architecture Flow

```text
              USERS
                |
       -------------------
       |        |        |
    Customer  Dealer   Admin
       |        |        |
       -------------------
                |
         REACT FRONTEND
             (Vite)
                |
         REST API REQUESTS
                |
        NODE.JS + EXPRESS
             BACKEND
                |
       -------------------
       |        |        |
    MongoDB  Cloudinary  Authentication
     Atlas    Storage     & APIs
       |        |        |
       -------------------
                |
        RESPONSE TO FRONTEND
                |
        DASHBOARDS & ORDERS
```

### Architecture Explanation

1. **Frontend:** React.js handles the user interface and provides separate dashboards for customers, dealers, and administrators.
2. **Backend:** Node.js and Express.js handle authentication, business logic, product management, order processing, and payment operations.
3. **Database:** MongoDB Atlas stores user information, products, orders, invoices, and transaction records.
4. **Image Management:** Cloudinary handles product image storage and retrieval.
5. **API Communication:** The frontend communicates with the backend through REST APIs.
6. **Deployment:** The frontend is hosted on Vercel and the backend is deployed on Render.

---

## 5. Setup and Installation Instructions

### Prerequisites

Before installing the project, make sure you have:

- Node.js installed.
- npm installed.
- Git installed.
- MongoDB Atlas account.
- Cloudinary account (if using image upload functionality).

### Step 1: Clone the Repository

```bash
git clone YOUR_PUBLIC_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Sunrise-Agri-Products
```

### Step 3: Install Frontend Dependencies

If the frontend source code is included:

```bash
cd frontend
npm install
```

### Step 4: Install Backend Dependencies

Open another terminal:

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

Create a frontend `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

**Important:** Replace the example values with your own credentials. Never upload API keys, passwords, database credentials, or secret environment files to a public repository.

---

## 6. Instructions to Run the Application

### Start the Backend

```bash
cd backend
npm run dev
```

The backend will run on:

```text
http://localhost:5000
```

### Start the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

Vite will provide the local development URL, usually:

```text
http://localhost:5173
```

Open the URL in your browser to access the application.

**Note:** The installation commands above describe the expected frontend/backend folder structure. They apply when the corresponding source code is included in the repository.

---

## 7. Screenshots and Live Demonstration

### Live Application

🌐 **Visit the Website:** https://sunriseagriproduct.in

The deployed website provides access to the actual business platform.

### Application Modules

- Public Home Page
- Customer Authentication
- Dealer Authentication
- Admin Dashboard
- Customer Product Management
- Dealer Product Management
- Shopping Cart and Order Management
- Payment and Transaction Management
- Invoice Management

### Screenshots

Screenshots of the application can be added to the repository under:

```text
screenshots/
    home-page.png
    admin-dashboard.png
    customer-dashboard.png
    dealer-dashboard.png
    products-page.png
    orders-page.png
```

To display a screenshot in this README, use:

```markdown
![Home Page](screenshots/home-page.png)
```

---

## 8. AI Development Experience – Using Code0

During the development of Sunrise Agri Products, I explored AI-assisted development using Code0 to improve development productivity, solve technical challenges, and build application features more efficiently.

AI assistance helped me explore implementation approaches, generate development ideas, identify potential bugs, and improve the overall application structure.

I used AI as a development assistant while maintaining control over the application logic, testing, debugging, and final implementation.

### How AI Assisted My Development

- Explored different approaches for implementing full-stack application features.
- Improved the structure of React components and application layouts.
- Identified possible issues in frontend and backend communication.
- Explored solutions for database operations and API integration.
- Improved the usability and responsiveness of dashboard interfaces.

---

## 9. Specific Tasks Where I Used Code0

Here are some interesting development tasks explored with AI assistance during the project:

**1. Smart Agricultural Product Ordering System**

Explored how to calculate product quantities based on the customer's selected agricultural land area, product size, and acre coverage.

**2. Automated Dealer Billing Calculation**

Worked on the logic for calculating case-based product prices, bottle quantities, discounts, GST, and final invoice amounts.

**3. Role-Based Dashboard Development**

Explored implementation approaches for separate customer, dealer, and administrator dashboards with role-specific access and navigation.

**4. Payment Verification and Order Management**

Explored ways to handle payment screenshot submissions, pending payments, administrator approvals, and order status updates.

**5. Responsive Business Dashboard Design**

Used AI-assisted development ideas to improve dashboard layouts, mobile navigation, product displays, and the overall user experience.

These tasks demonstrate how AI-assisted development can support practical problem-solving in a real-world full-stack application.

---

## 10. Deployment Information

The application is deployed and accessible through the following production website:

🌐 **Live Website:** https://sunriseagriproduct.in

Deployment technologies:

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas
- Image Storage: Cloudinary

---

## 11. Source Code and Collaboration

The original production source code of Sunrise Agri Products is maintained in a **private GitHub repository**.

This public repository is created to showcase the project, its architecture, features, technologies, and development experience.

Since this is a working website developed for my family's business, the production source code is kept private.

### Interested in Collaborating?

If you are interested in exploring the implementation, discussing the architecture, or collaborating on this project, you can share your **GitHub username (GitHub ID)** with me.

I can review your request and provide access to the private source-code repository through a GitHub collaborator invitation where appropriate.

---

## 12. Future Enhancements

- Advanced sales analytics and reporting.
- Improved inventory and stock management.
- Automated order and payment notifications.
- Enhanced mobile experience.
- Additional business automation features.
- AI-assisted agricultural product recommendations.

---

## 13. Author

**Developed by:** Mohan

**Project:** Sunrise Agri Products

**Project Category:** Full-Stack Web Development

**Live Website:** https://sunriseagriproduct.in

**GitHub:** https://github.com/Mohankarthik4952

---

⭐ If you find this project interesting, feel free to explore the repository and connect with me for collaboration opportunities.

**Built with technology to support and digitize a real-world family agricultural business.** 🌱
