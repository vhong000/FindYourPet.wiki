# API Documentation for FindYourPet

## Authentication

`POST /api/auth/register`

``` 
req: {
  header: {
    content-type: application/json
  }
  body: {
    email: string,
    firstName: string,
    lastName: string
  }
}
```


## Pets
