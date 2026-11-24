# Project Overview

The Student Portfolio Microservice aims to provide a platform where students can showcase their projects, skills, and academic achievements. It's built with scalability and modularity in mind, allowing for independent development and deployment of the frontend and backend components.

## Architecture

**The application follows a simple microservice pattern:**

## Frontend: A client-side application (e.g., React, Angular, Vue.js) responsible for the user interface and interactions

    Frontend: A client-side application (e.g., React, Angular, Vue.js) responsible for the user interface and interactions.

    Backend: A server-side application (e.g., Node.js with Express, Python with Flask/Django, Java with Spring Boot) that handles business logic, API requests, and interacts with the database.

    Transactions: A service specifically for managing and processing all financial transactions related to student portfolios, such as payments for premium features or certifications.

    Nginx: Serves as the entry point for all incoming HTTP requests. It acts as a reverse proxy, directing requests to either the frontend static files or proxying API calls to the backend service.

    MongoDB: A NoSQL database used by the backend service to store all application data (e.g., student profiles, project details, skills).


                    +------------------+
                    |      Client      |
                    |   Web Browser    |
                    +------------------+
                             |
                             v
                    +------------------+
                    | NGINX Gateway    |
                    | Public Port 80   |
                    +------------------+
                       /     |      \
                      v      v       v
              +----------+ +---------+ +--------------+
              | Frontend | | Backend | | Transactions |
              | HTML/CSS | | Flask   | | Node/Express |
              | Port 80  | |Port 5000| | Port 3000    |
              +----------+ +---------+ +--------------+
                                \          /
                                 v        v
                              +--------------+
                              |   MongoDB    |
                              |  Port 27017  |
                              +--------------+

## Technologies Used

    Frontend: HTML/CSS/JS for the student portfolio website, served by NGINX

    Backend: Python/Flask for registration, login, session management, deposits, withdrawals, and balance display

    Transactions: JavaScript with Node.js and Express, using the MongoDB Node.js driver to retrieve transaction records and group them by month and year

    Database: MongoDB for storing user accounts, password hashes, balances, and transaction records

    API Proxy/Web Server:  NGINX as the reverse proxy and single public entry point, routing requests to the portfolio, banking backend, and transactions service

    Containerization (Recommended): Docker and service-specific Dockerfiles to package the applications. Docker Compose to configure and run the multi-container stack

    CI: Github Actions configured in .github/workflows/ci.yml
