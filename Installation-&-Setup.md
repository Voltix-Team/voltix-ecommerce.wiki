## Backend (Django):   
1. python -m venv venv   
1. source venv/Scripts/activate (or venv\Scripts\activate on Windows)   
1. pip install -r requirements.txt   
1. python manage.py migrate   
5. python manage.py loaddata products/fixtures/initial_products.json - to load the products to your DB automatically
1. python manage.py runserver   


## Frontend (React):   
1. npm install   
1. npm start