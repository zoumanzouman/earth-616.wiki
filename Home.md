# Project Journal: Facilities Directory Website

## Overview
This project aimed to create a simple yet efficient Facilities Directory website where users can search for local services such as restaurants, hospitals, shops, and places to visit. The project evolved as we tackled several challenges, reduced the initial project scope, and focused on the core features that could be delivered effectively.

### Project Idea: How We Came Up with the Concept
Initially, our idea was to build an interactive website that would allow users to not only search for facilities but also receive suggestions, interact with different services, and even integrate various external APIs for dynamic content. However, after one of our team members left the project to join another group, we decided to reduce the scope and focus on building a more manageable solution: a Facilities Directory.

**The goal of the Facilities Directory was simple: allow users to search for local facilities (restaurants, shops, hospitals, places to visit) and view key information such as the name, location, and contact details of these facilities.**

### Why It's Important
In modern times, with rapid urbanization and a plethora of services available, a simple, easy-to-use directory can make a big difference for users trying to locate essential services. Our website aims to be a centralized platform that provides quick access to local services, which is especially valuable for newcomers or tourists in an area. It serves to meet the basic need for information accessibility in an increasingly information-overloaded world.

## Project Structure

### Backend
The backend is built using FastAPI, a modern and fast web framework for building APIs in Python. It integrates with a SQLAlchemy database to store facility details and uses JWT-based authentication for admin login and authorization.

### Key Features:
* FastAPI handles routing and data requests.
* SQLAlchemy manages data persistence in the database.
* Admin authorization using JWT tokens.
* Facilities are categorized into four types: restaurants, shops, hospitals, and places to visit.
* Search functionality that allows users to search for facilities by name.
* Static files for styling and rendering.

### Frontend
The frontend is built using Jinja2 templates to render HTML pages served by FastAPI. We incorporated Bootstrap CSS for styling and responsive design.

### Key Pages:
Home page (facility search and category browsing).
Admin login page.
Admin dashboard (protected by JWT token authentication).

### CSS
We used custom CSS for additional styling, particularly to create a professional and modern look for the user interface. The main design principles focused on simplicity, responsiveness, and readability.

## Challenges and Solutions

### 1. Initial Challenge: Scope Reduction
**Challenge**
After one of our team members left the project, we realized we could not complete the originally planned interactive website.
**Solution**
We reduced the scope of the project and focused on building a Facilities Directory. This allowed us to move forward with the remaining team members and complete a functional project within a manageable time frame.

### 2. Admin Authorization Page
**Challenge**
The admin authorization page was one of the most critical features since it allowed admins to log in and manage the directory. We faced challenges in securely implementing the login functionality and protecting the admin dashboard using JWT tokens.
**Solution**
We implemented JWT-based authentication using FastAPI’s OAuth2PasswordBearer and JWT libraries. Admins log in using their credentials, and if successful, a JWT token is returned. This token is then used to grant access to the admin dashboard, ensuring that only authorized users can make changes. However we have not completed the administration panel, and are intending to continue working on that. The login page has been set up. 

### 3. Search Suggestion Implementation
**Challenge**
We wanted to add search suggestions for the search functionality (where suggestions would automatically appear as the user typed in a search term), but we faced roadblocks when trying to integrate it with JavaScript. Implementing this feature would require rewriting significant portions of the frontend code, which was beyond our current time and expertise.
**Solution**
We decided to leave out search suggestions and focus on the core functionality of search, allowing users to enter queries and receive results without dynamic suggestions.

### 4. General Debugging and Testing
**Challenge**
Debugging across both the backend (FastAPI) and frontend (HTML templates) required careful attention to ensure smooth integration, especially when testing features like the admin login or database queries.
**Solution**
We regularly used manual testing and logging within the code to identify issues. For example, logging search queries helped us debug issues with case-insensitive search in the database. We also used FastAPI’s Swagger UI for API testing during development.

## Final Project Structure
Here is an outline of the structure of our project:

### Backend
FastAPI Framework
SQLAlchemy for database management
JWT-based admin authentication
Routing for various pages (homepage, admin login, category pages, etc.)
Search Functionality to allow users to search for facilities by name
Models for User, Restaurant, Shop, Hospital, and PlaceToVisit
### Frontend
Jinja2 Templates for rendering HTML
Bootstrap CSS for responsive and clean design
HTML Templates for admin login, dashboard, and main website page

### Admin Features
Admin can log in using username and password.
Admin token expires after a certain time (managed using JWT tokens).
Admin-only route to manage facilities and view the dashboard.
Search Features
Search by name for facilities using SQLAlchemy queries.
Categories for browsing facilities: restaurants, shops, hospitals, places to visit.

## SWOT Analysis
### Strengths
* Simple and Intuitive: The directory is straightforward to use and designed for quick access to information.
* Secure Admin Functionality: Admins can manage the content securely using JWT authentication.
* Scalable: Built on FastAPI, which is lightweight and fast, the project can be easily scaled to accommodate more categories or integrate external APIs.
### Weaknesses
* No Dynamic Search Suggestions: While users can search for facilities, they do not receive suggestions as they type due to the absence of JavaScript integration.
* Limited Features: The scope reduction limited us to a simple directory. We had to drop additional interactive elements such as user reviews or dynamic filtering.
### Opportunities
* Expansion: The directory could be expanded to include more services, categories, or external API integrations.
* Mobile Optimization: The design is responsive, and future work could focus on optimizing the user experience for mobile devices.
### Threats
* Security Risks: As with any web application, the system could be vulnerable to security breaches if not properly maintained (e.g., token mismanagement or SQL injection attacks).
* Competition: Many existing services already provide detailed information about local facilities (Google Maps, Yelp, etc.), so distinguishing this service from others would be challenging.

## Conclusion
This project was an excellent learning opportunity for our team, allowing us to dive into web development with FastAPI, authentication mechanisms, and frontend-backend integration. While we faced challenges with scope reduction, admin authorization, and the decision not to implement certain features, we ended up with a functional and user-friendly Facilities Directory that met the core objectives of the project.

## Future Work
* Implement Search Suggestions: Rewriting the frontend to include JavaScript for dynamic search suggestions.
* Expand Categories: Add more categories or subcategories for facilities.
* User Reviews: Enable users to leave reviews for facilities, potentially with a rating system.
* API Integration: Fetch live data from external sources such as Google Places or other APIs to keep the directory updated.
* Admin Panel: While a login page has been set-up, the authorization process is not yet complete. 

## GitHub Commit History
* Initial Commit - Set up FastAPI project and initialized database models.
* Add Search Functionality - Implemented search functionality for facilities.
* Admin Login - Implemented admin authentication using JWT tokens.
* Frontend Templates - Integrated HTML templates with Jinja2.
* CSS Styling - Added Bootstrap CSS for a clean and responsive design.
* Testing and Bug Fixes - Resolved bugs related to routing and database queries.
* Final Touches - Added footer, category browsing, and polished the admin dashboard.

**This concludes our project journal. We believe this documentation reflects the journey we took in building our Facilities Directory and hope it serves as a valuable reference for future improvements.**

