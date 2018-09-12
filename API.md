Statup includes a RESTFUL API so you can view, update, and edit your services with easy to use routes.

## Authentication

HTTP Request Header: `Authorization: API SECRET HERE`

## Main Route `/api`
The main API route will show you all services and failures along with them.

## Services
The services API endpoint will show you detailed information about services and will allow you to edit/delete services with POST/DELETE http methods.

### Viewing All Services
- Endpoint: `/api/services`
- Method: `GET`

### Viewing Service
- Endpoint: `/api/services/{id}`
- Method: `GET`

### Updating Service
- Endpoint: `/api/services/{id}`
- Method: `POST`

POST Data:
```json
{
    "name": "Updated Service",
    "domain": "https://google.com",
    "expected": "",
    "expected_status": 200,
    "check_interval": 15,
    "type": "http",
    "method": "GET",
    "post_data": "",
    "port": 0,
    "timeout": 10,
    "order_id": 0
}
```

### Deleting Service
- Endpoint: `/api/services/{id}`
- Method: `DELETE`

Response:
```json
{
    "status": "success",
    "id": 4,
    "type": "service",
    "method": "delete"
}
```

## Users
The users API endpoint will show you users that are registered inside your Statup instance.

### View All Users
- Endpoint: `/api/users`
- Method: `GET`

### Viewing User
- Endpoint: `/api/users/{id}`
- Method: `GET`

### Creating New User
- Endpoint: `/api/users`
- Method: `POST`

POST Data:
```json
{
    "username": "newadmin",
    "email": "info@email.com",
    "password": "password123",
    "admin": true
}
```

### Updating User
- Endpoint: `/api/users/{id}`
- Method: `POST`

POST Data:
```json
{
    "username": "updatedadmin",
    "email": "info@email.com",
    "password": "password123",
    "admin": true
}
```

### Deleting User
- Endpoint: `/api/services/{id}`
- Method: `DELETE`

Response:
```json
{
    "status": "success",
    "id": 3,
    "type": "user",
    "method": "delete"
}
```
