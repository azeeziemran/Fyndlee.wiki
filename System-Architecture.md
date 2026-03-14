# System Architecture

Fyndlee is built using a client-server architecture.

Main components:

User Device
   |
Flutter Mobile App
   |
REST API
   |
Backend Server
   |
Database + Monitoring Engine

Frontend
Flutter mobile application responsible for the user interface and user interactions.
Backend
Django-based API that handles authentication, monitoring logic, and communication with external services.
Database
Stores user accounts, monitoring rules, and system data.