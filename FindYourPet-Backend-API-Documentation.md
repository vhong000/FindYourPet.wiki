# API Documentation for FindYourPet

## Authentication

**URL**
```
POST /api/auth/register
```

**Request**
``` 
header: {
	content-type: application/json
}
body: {
	email: STRING,
	firstName: STRING,
	lastName: STRING
}
```

**Response**
```
Status: 200
---
{ msg: "user created" }
```

**URL**
```
POST /api/auth/login
```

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
}
```

## Pets

**URL**
```
POST /api/pet
```

**Request**
```
header: {
	content-type: application/json
}
body: {
	user_id: INTEGER,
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

**URL**
```
GET /api/pet
```

**Response**
```
Status: 200
---
[{
	id: INTEGER,
	species: STRING,
	breed: STRING,
	name: STRING,
	dob: STRING,
	description: STRING,
	gender: STRING,
	userId: INTEGER
}]
```

**URL:**
`GET /api/pet/user/:user_id`

**Response**
```
Status: 200
---
[Pet.model]
```
