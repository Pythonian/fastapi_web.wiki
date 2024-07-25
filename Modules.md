This application follows a modular structure. A module is like an app that implements a particular feature. Each module contains models, routes, schemas, and services. This guide outlines the file structure and the required components for each module.

**File Structure**
------------------

The file structure for each module should follow this pattern:

```
api
└── v1
    ├── models
    │   ├── __init__.py
    │   └── <module>.py
    ├── routes
    │   ├── __init__.py
    │   └── <module>.py
    ├── schemas
    │   ├── __init__.py
    │   └── <module>.py
    └── services
        ├── __init__.py
        └── <module>.py
```

**Steps to Add a New Module**
-----------------------------

**1. Create a New Model**

Location: `api/v1/models/<module>.py`

- Define database models and ORM mappings.

**2. Create a New Schema**

Location: `api/v1/schemas/<module>.py`

- Define Pydantic schemas for request and response validation.

**3. Create a New Service**

Location: `api/v1/services/<module>.py`

- Define business logic and interactions with the database.

**4. Create a New Router**

Location: `api/v1/routes/<module>.py`

- Define API endpoints and route handlers.

**5. Register the Router**

Location: `api/v1/routes/__init__.py`

- Import and include the new router.

