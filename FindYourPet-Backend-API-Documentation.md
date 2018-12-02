# API Documentation for FindYourPet

## Authentication

**URL:** ` POST /api/auth/register `

Registers a user

**Request**
``` 
header: {
	content-type: application/json
}
body: {
	email: STRING,
	firstName: STRING,
	lastName: STRING,
	address: STRING,
	city: STRING,
	state: STRING,
	zipcode: STRING,
	phoneNumber: STRING,
	password: STRING
}
```

**Response**
```
Status: 200
---
{ msg: "user created" }
```

**URL:** ` POST /api/auth/login `

Login for user

**Request**
```
header: {
	content-type: application/json
}
body: {
	email: STRING,
	password: STRING,
}
```

**Response**
```
Status: 200
---
{
	id: INTEGER,
	firstName: STRING,
	lastName: STRING,
	email: STRING
	address: STRING,
	city: STRING,
	state: STRING,
	zipcode: STRING,
	phoneNumber: STRING,
}
```

## Pets

**URL:** ` POST /api/pet `

Post a Pet

**Request**
```
header: {
	content-type: application/json
}
body: {
	species: STRING,
	breed: STRING,
	name: STRING,
	dob: STRING,
	description: STRING,
	gender: STRING
}
```

**Response**
```
Status: 200
---
{ msg: "pet posted" }
```

**URL** ` GET /api/pet `

Get all available pets

**Response**
```
Status: 200
---
[Pet.model]
```

**URL:** `GET /api/pet/user/:user_id`

Get pets by User Id

**Response**
```
Status: 200
---
[Pet.model]
```

**URL** `GET /api/pet/zipcode/:zipcode`

Get pets by zipcode

**Response**
```
Status: 200
---
[Pet.model]
```

**URL** `GET /api/pet/owner/:pet_id`

Get owner of pet

**Response**
```
Status: 200
---
User.model
```

# Users

**URL** ` POST /api/user/interested `

Post for being interested in pet

**Request**
```
header: {
	content-type: application/json
}
body: {
	petId: INTEGER
}
```

**Response**
```
Status: 200 OK
---
{ msg: "requested interest" }

Status: 400
---
Pet belongs to user

Status: 404
---
Unauthorized
```

**URL** ` GET /api/user/interested `

Get all interested pets

**Request**
```
Status: 200
---
[Pet.model]

Status: 404
---
Unauthorized
```

**URL** ` GET /api/user/interested/:pet_id`

Get all users interested in pet

**Request**
```
Status: 200
---
[User.model]

Status: 404
---
Unauthorized
```
