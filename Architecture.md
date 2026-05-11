# Backend Structure: 
Built using Django and Django REST Framework. Business logic is stored in reusable layers like models and services rather than just views.  
# Frontend Structure: 
A React application that handles the user interface and communicates with the backend via API calls.  
# Communication: 
The frontend makes HTTP requests to the Django API, handling loading states, errors, and authentication tokens (JWT).