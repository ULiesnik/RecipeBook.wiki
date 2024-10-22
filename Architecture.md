![image](https://github.com/user-attachments/assets/b04aad59-4e6a-41ee-8454-b41e77b37103)

This architecture diagram describes a web application built using ASP.NET Core MVC, divided into multiple layers, utilizing Razor Pages for the frontend, and interacting with a PostgreSQL database and an external SMTP service for email delivery.

1. **User** – Represents the client interacting with the web application.

2. **Backend Cluster:**

    * **ASP.NET Core MVC (Web)** – The web application responsible for handling user requests, serving the interface, and facilitating communication between the frontend and backend layers.
    * **Business Logic Services (Business)** – The business logic layer where application rules and processing occur.
    * **Data Access Layer (Data)** – The data access layer that manages interactions with the database.
3. **PostgreSQL Database (PostgreSQL DB)** – A centralized database that stores and retrieves data through the data access layer.

4. **Frontend Cluster:**
    * **Razor Pages **– The frontend component responsible for rendering pages to be displayed in the user's browser.

5. **Mailtrap SMTP** – An external email service used to send emails, invoked by the business logic to deliver messages to the user.