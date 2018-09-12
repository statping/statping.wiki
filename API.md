Statup includes a RESTFUL API so you can view, update, and edit your services with easy to use routes.

## Authentication

HTTP Request Header: `Authorization: API SECRET HERE`

## Main Route `/api`
The main API route will show you all services and failures along with them.

## Services
The services API endpoint will show you detailed information about services and will allow you to edit/delete services with POST/DELETE http methods.

#### Viewing All Services
- Endpoint: `/api/services`
- Method: `GET`

#### Viewing Service
- Endpoint: `/api/services/{id}`
- Method: `GET`

#### Updating Service
- Endpoint: `/api/services/{id}`
- Method: `POST`

#### Deleting Service
- Endpoint: `/api/services/{id}`
- Method: `DELETE`

## Users
The users API endpoint will show you users that are registered inside your Statup instance.

#### View All Users
- Endpoint: `/api/users`
- Method: `GET`

#### Viewing User
- Endpoint: `/api/users/{id}`
- Method: `GET`

#### Updating User
- Endpoint: `/api/users/{id}`
- Method: `POST`

#### Deleting User
- Endpoint: `/api/services/{id}`
- Method: `DELETE`

