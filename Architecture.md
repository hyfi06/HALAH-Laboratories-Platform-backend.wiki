# REST API
The app has a layered architecture and modular.

## Authentication

This layer management the authentication. The api use basic authentication and api key for sing in and generate a JSON Web Token (jwt). All routes use bearer token authentication. This layer maintain high security, and can be improved without affecting the routes.

## Routes

This layer management the endpoints. This is modular, each endpoint is independent. We have next endpoints
### `/api/auth`

This route handles authentication. [See more](/components/auth).

### `/api/users`

This route handles users. [See more](/components/users).

### `/api/exams`

This route handles enables medical exams. [See more](/components/exams).

### `/api/orders`

This route handles patients orders. [See more](/components/orders).

### `/api/results`

This route handles results of test. [See more](/components/results).

### `/api/pdfs`

This route handles test results pdf. [See more](/components/pdfs).

### `/api/messages`

This route handles messages. [See more](/components/messages).


## Validation

## Services

## Data