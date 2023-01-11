# Operation_poste website structure

## This project is using the MVC pattern.

**MVC** relies on 3 main types of component :
- **Models** : The models are **PHP classes** that represent the different tables of the database. **Database access methods** are placed here.
- **Views** :  The views are html or php files that are used for display purpose (header, footer, forms, tables, navbar)
- **Controller** : The controllers handle the user actions. They receive instructions from the router and call the models and the views to fulfill the user requests.