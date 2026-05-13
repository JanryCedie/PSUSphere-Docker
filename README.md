# PSUSphere

PSUSphere is a Django-based student organization management system.

## Features
- Manage Colleges, Programs, and Organizations.
- Track Student memberships in various organizations.
- Custom Admin interface with search and filters.
- Data generation command for easy testing.

## Setup
1. Create a virtual environment: `python -m venv psusenv`
2. Activate the environment: `.\psusenv\Scripts\activate`
3. Install dependencies: `pip install -r requirements.txt`
4. Navigate to the projectsite folder: `cd projectsite`
5. Run migrations: `python manage.py migrate`
6. Run the data generation command: `python manage.py create_initial_data`
7. Start the server: `python manage.py runserver`

## Authors
- Janry (Developer)
- Peter Joshua (Developer)

## Docker Setup

To run this project using Docker, follow these steps:

### 1. Development (Build and Run)
Use this if you want to build the image locally and have live-reloading (volumes):

```bash
# Build and start the container
docker-compose up --build -d

# View logs
docker-compose logs -f web

# Create a superuser
docker-compose exec web python projectsite/manage.py createsuperuser

# Run initial data generation (if needed)
docker-compose exec web python projectsite/manage.py create_initial_data
```

### 2. Client Usage (Pull and Run)
If you are a client using the pre-built image from Docker Hub:

```bash
cd for_client
docker-compose up -d
```

The application will be available at [http://localhost:8000](http://localhost:8000).
