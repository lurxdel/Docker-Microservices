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

## Guide Questions

**1. How does Django support microservices development?**
Django supports microservices development by allowing developers to create lightweight, independent projects that can act as individual services. By using standard features like `JsonResponse` or third-party packages like Django REST Framework (DRF), each Django project can easily expose RESTful APIs to communicate with other services. Its modular "app" structure also makes it simple to separate domains.

**2. What advantages do containers provide for Django deployment?**
Containers provide portability, consistency, and reproducibility. They package the Django application with all its dependencies (Python version, libraries in requirements.txt, OS-level dependencies) into a single artifact, ensuring it runs exactly the same way in development, testing, and production. Containers are also lightweight compared to virtual machines, start up quickly, and make it easy to scale up multiple instances of a Django service.

**3. How would you enable service-to-service communication?**
In a microservices architecture, services can communicate synchronously using HTTP APIs (e.g., one service making an HTTP GET or POST request to another via Python's `requests` module). In a Docker Compose environment, they can communicate directly using their service names as hostnames (e.g., `http://product-service:8000`). For asynchronous communication and better decoupling, message brokers like RabbitMQ, Apache Kafka, or Redis Pub/Sub can be used.

**4. How can this setup be scaled using Kubernetes?**
To scale this setup with Kubernetes, you would convert the Docker Compose configurations into Kubernetes manifests (Deployments, Services, ConfigMaps). Kubernetes allows you to run multiple replicas of the `user_service` and `product_service` pods for high availability and load balancing. You can use the Horizontal Pod Autoscaler (HPA) to automatically scale the number of service instances based on CPU or memory usage. Kubernetes Services will then provide stable internal IPs and load-balance traffic across the available pods.

### Acknowledgment

We are grateful to our instructors for their guidance and support throughout the development of this project. 

This work reflects my learning journey as a programmer.

## Disclaimer 
<div align="center"> 
  I do not own the names, information or references included in this project they are used purely as placeholders. <br> 
  All trademarks, service marks, trade names, and other intellectual property rights belong to their respective owners.  <br><br>

  Made with 💗 by <a href="https://github.com/lurxdel"><strong>Lurxdel</strong></a>
</div>

