# Docker Microservices

This repository contains a lab exercise demonstrating how to deploy Django microservices using Docker Compose.

## Project Structure

- `django-lab2/`: Contains the main project files for Lab 2.
  - `user_service/`: A Django microservice that returns a JSON response indicating the user service is running.
  - `product_service/`: A Django microservice that returns a JSON response indicating the product service is running.
  - `docker-compose.yml`: Docker Compose configuration to orchestrate both microservices on ports 8001 and 8002.

## Technologies Used

- Python 3.10
- Django
- Docker & Docker Compose

## How to Run

1. Clone the repository.
2. Navigate to the `django-lab2` directory.
3. Run `docker-compose up --build -d`
4. Access the services at:
   - User Service: `http://localhost:8001/users/`
   - Product Service: `http://localhost:8002/products/`
