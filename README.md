# Hello World Web Application

## Project Description
This is my first Cloud Computing / DevOps internship project.
I created a simple Hello World web application and deployed
it using Docker and Nginx.

## Technologies Used
- Docker
- Nginx
- HTML
- GitHub

## Project Files
- index.html – Contains the Hello World webpage.
- Dockerfile – Contains instructions to build the Docker image.
- README.md – Project documentation.

## Steps to Run the Project

Build the Docker image:

docker build -t hello .

Run the Docker container:

docker run -d -p 8080:80 hello

Open the application in a browser:

http://localhost:8080

## Expected Output
Hello World

## Learning Outcomes
- Learned basic Docker commands.
- Created a Docker image.
- Ran a Docker container.
- Deployed a simple web application using Nginx.
- Learned to push project files to GitHub.
