# angulartest

A simple Angular project setup with Docker support.

## Features

- Angular application
- Modular project structure
- Unit testing with Jasmine and Karma
- Docker multi-stage build
- Nginx for serving the production application

## Prerequisites

- Node.js
- npm
- Docker Desktop

## Run Locally

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
npm start
```

## Run Using Docker

Build the Docker image:

```bash
docker build -t angular-sample:v1 .
```

Run the container:

```bash
docker run -d -p 8080:80 --name angular-app angular-sample:v1
```

Open in your browser:

http://localhost:8080

## Stop Container

```bash
docker stop angular-app
docker rm angular-app
```

## License

This project is open-source.
