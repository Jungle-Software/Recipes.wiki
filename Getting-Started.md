### Installation
Installing our project has never been easier! Since our database (PostgreSQL), backend (Django), and frontend (React) each have their own container,
simply clone and run the following command in the root of the project (this also goes for every other `docker-compose` command in the project):
- `docker-compose up -d --build`

Now, you can access the app by navigating to http://localhost:3000/ in your browser.

In order to access the admin panel, you will need to create a super user in Django. You can do so by running the following command:
- `docker-compose exec django python manage.py createsuperuser` 
and following the prompt.
Then, you can access the admin panel at http://localhost:8080/graphql/admin to perform CRUD (create, read, update and delete) operations on any object/model locally.

As you may have noticed, the PostgreSQL database, Django backend, and React frontend are all in separate containers. 

### Accessing Containers
Sometimes, you will need to access the containers directly to perform tests, update snapshots or otherwise interact with the app outside of the code itself. To do so you can access the bash terminal of any container by running:
- `docker-compose exec -it <service_name> /bin/bash`

Available services are:
- `django` (running the `django_container` container)
- `react` (running the `react_container` container)
- `postgres` (running the `postgres_container` container)

*Note: To actually access the PostgreSQL database, you must also run `psql -U postgres` after entering the postgres container*

You can also run a single command directly in the container using the following:
- `docker-compose exec -it <service_name> <your_entire_command>`

(ex: `docker-compose exec django python manage.py createsuperuser`)
