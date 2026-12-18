# SportsPulse

SportsPulse is a sports news website built with HTML, CSS, JavaScript, PHP and MySQL. It shows live sports news from the [News API](https://newsapi.org/), lets an admin add, edit and delete articles through a web interface, and sends a confirmation email to newsletter subscribers using PHPMailer. Football, basketball, cricket (IPL), kabaddi, badminton, athletics, the Olympics and more are covered.

> Web Technology project (course 21BTCS36C02), B.Tech Computer Science and Engineering, Unitedworld School of Computational Intelligence, Karnavati University. April 2024.

![Home page before login](screenshots/home-before-login.png)

## Contents

- [Problem statement](#problem-statement)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Screenshots](#screenshots)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Target users](#target-users)
- [Future work](#future-work)
- [References](#references)
- [Author](#author)

## Problem statement

SportsPulse aims to give fans one place for breaking news, analysis, scores, highlights, trade rumors and expert commentary across many sports. The project addresses the features needed for that: controlled access to content, a way for admins to publish their own articles, real-time news from an external source, and a newsletter to keep readers coming back.

## Features

- **User authentication and access control.** Users register with a name, email and password, then log in. Sessions restrict news content to logged-in users, and visitors who are not logged in are sent to the login page.
- **Newsletter subscription.** Users enter their email in the footer. PHPMailer sends a "Thanks for subscribing" confirmation email.
- **Article management (CRUD).** Admins add news with a title, brief, description and image, and can edit or delete any article. Articles are stored in MySQL.
- **Real-time news.** Category pages (IPL, Kabaddi, Badminton, Athletics, Olympics, All) fetch articles from the News API with JavaScript and render them without a page reload. A search box queries the API for any topic.
- **Responsive interface.** HTML and CSS layout with an image hero, "Editor Picks" cards, category navigation and an About page describing the stack.

## Tech stack

| Layer | Technology | Used for |
| --- | --- | --- |
| Frontend | HTML, CSS, JavaScript | Page structure, styling, dynamic rendering of fetched articles |
| Backend | PHP | Authentication, sessions, article CRUD, form handling |
| Database | MySQL | User accounts and admin-created articles |
| Email | [PHPMailer](https://github.com/PHPMailer/PHPMailer) | Newsletter confirmation emails over Gmail SMTP |
| News data | [News API](https://newsapi.org/) | Real-time sports articles per category and search |
| Local server | [XAMPP](https://www.apachefriends.org/) | Apache + MySQL for development |

## How it works

**User flow**

1. A user registers or logs in. Only logged-in users can reach the news content.
2. The user browses category pages, which load articles from the News API, or the "All News" page, which lists articles added by the admin.
3. Clicking "Read More" opens the full article.
4. The user can subscribe to the newsletter and receives a confirmation email.

**Backend flow**

1. `login system/register_form.php` and `login_form.php` check credentials against the `user_forms` table and start a PHP session.
2. `add_news.php`, `edit_news.php` and `delete_article.php` handle article CRUD on the `newss` table and save uploaded images to `uploads/`.
3. `all.php` and `article.php` read articles from MySQL and render them.
4. `submit_email.php` sends the confirmation email through PHPMailer.
5. The scripts in `js/` call `https://newsapi.org/v2/everything` with a category query and paginate the results (15 per page).

```
User ──► Register / Login ──► Home ──┬──► Category pages ──► News API
                                     ├──► All News ──► Article ──► Edit / Delete (MySQL)
                                     ├──► Add News (admin) ──► MySQL + uploads/
                                     └──► Newsletter ──► PHPMailer ──► Confirmation email
```

## Screenshots

### Home page before login
![Home page before login](screenshots/home-before-login.png)

### Registration page
![Registration page](screenshots/register.png)

### Login page
![Login page](screenshots/login.png)

### Home page after login
![Home page after login](screenshots/home-after-login.png)

### All News page
Shows the news added by the admin through the web interface.

![All News page](screenshots/all-news.png)

### Article page with Edit and Delete
![Article with edit and delete buttons](screenshots/article-edit-delete.png)

### Edit Article page
![Edit Article page](screenshots/edit-article.png)

### Add News page (admin)
![Add News page](screenshots/add-news.png)

### IPL page
Articles fetched live from the News API.

![IPL page](screenshots/ipl.png)

### Email newsletter section
![Email newsletter section](screenshots/newsletter.png)

### Newsletter subscription mail
![Newsletter subscription mail](screenshots/newsletter-mail.png)

### About page
![About page](screenshots/about.png)

## Project structure

```
SportsPulse-main/
├── index.html              # Home page
├── all.php                 # All News (articles from MySQL)
├── article.php             # Single article view with Edit / Delete
├── add_news.html / .php    # Add article form and handler
├── edit_article.php        # Edit article form
├── edit_news.php           # Edit article handler
├── delete_article.php      # Delete article handler
├── submit_email.php        # Newsletter email via PHPMailer
├── db_connection.php       # MySQL connection for the `sports` database
├── login system/           # Register, login, logout, `user_db` connection
├── html/                   # Category pages (IPL, Kabaddi, Badminton, ...) and About
├── js/                     # News API scripts, one per category
├── css/                    # Stylesheets
├── images/                 # Site images
└── uploads/                # Images uploaded with admin articles
```

## Getting started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) (Apache, PHP, MySQL)
- A free [News API](https://newsapi.org/) key
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) for sending emails

### 1. Copy the project

Place the project in XAMPP's `htdocs` folder and name the folder `sports`. The login page redirects to `http://localhost/sports/index.html`, so the folder name matters.

### 2. Create the databases

Start Apache and MySQL from the XAMPP control panel, open phpMyAdmin and run:

```sql
CREATE DATABASE user_db;
USE user_db;
CREATE TABLE user_forms (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);

CREATE DATABASE sports;
USE sports;
CREATE TABLE newss (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  brief TEXT,
  description TEXT,
  image VARCHAR(255)
);
```

The connection settings are in `db_connection.php` and `login system/config.php` (default XAMPP user `root` with no password).

### 3. Install PHPMailer

`submit_email.php` expects PHPMailer in a `phpmailer/` folder at the project root. Download it from [GitHub](https://github.com/PHPMailer/PHPMailer) and copy its `src/` folder to `phpmailer/src/`.

Then set your Gmail address and App Password in `submit_email.php`:

```php
$mail->Username = 'your-email@gmail.com';
$mail->Password = 'your-app-password';
```

### 4. Add your News API key

Set `API_KEY` at the top of each file in `js/`:

```js
const API_KEY = "your-news-api-key";
```

### 5. Run

Open [http://localhost/sports/login system/register_form.php](http://localhost/sports/login%20system/register_form.php), create an account and log in.

> Do not commit real passwords or API keys. The News API free plan only allows requests from `localhost`.

## Target users

- **Casual fans** who want recent scores, highlights and major headlines.
- **Avid fans** who follow specific teams, players or sports in detail, including schedules, statistics, trade rumors and commentary.
- **Newsletter subscribers** who want regular updates by email.
- **Registered users** who log in to read the full content.

## Future work

- User profiles with favorite teams, sports and players, plus personalized recommendations
- Comments, polls, quizzes, live chat during games and user-submitted articles
- Native iOS and Android apps
- An e-commerce store for merchandise and tickets with a secure payment gateway
- Analytics dashboards for admins
- Video highlights, interviews and podcasts
- Multiple languages and wider regional sports coverage
- AI-based content curation and a support chatbot
- WCAG accessibility compliance
- Role-based admin access, prepared statements and stronger password hashing (`password_hash`)

## References

1. [HTML tutorial](https://www.javatpoint.com/html-tutorial)
2. [CSS tutorial](https://www.javatpoint.com/css-tutorial)
3. [JavaScript tutorial](https://www.javatpoint.com/javascript-tutorial)
4. [PHPMailer](https://github.com/PHPMailer)
5. [XAMPP](https://www.apachefriends.org/)
6. [Canva](https://www.canva.com/)
7. [draw.io](https://draw.io/)
8. [MySQL](https://www.mysql.com/)
9. [SQL tutorial](https://www.javatpoint.com/sql-tutorial)
10. [PHP tutorial](https://www.javatpoint.com/php-tutorial)

## Author

**Tejas Uttare** (20210702018)
B.Tech CSE, Batch 2021–2025, Karnavati University
tejas21btce48@karnavatiuniversity.edu.in

Guided by **Ms. Rama Maliya**, Assistant Professor, USCI, Karnavati University.
