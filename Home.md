Welcome to the dulce-palette-API wiki!

The URl is https://dulce-palette-api.herokuapp.com/api/v1/

Endpoints are as follows.

# Signup
## POST
`/auth`
The body of the 

The body of the request needs your e-mail and password.
```
{
  "email": "dulce@woof.com",
  "password": "123456"
}
```

# Login
## POST
`/auth/sign_in`

The body of the request only needs to have your e-mail and password.
```
{
  "email": "dulce@woof.com",
  "password": "123456"
}
```

# Palette

## GET
`/palettes`

Your response will look like this:
```
{
  "id": 15,
  "color_palette": [
    "rgb(205, 242, 121)",
    "rgb(121, 216, 242)",
    "rgb(197, 121, 242)",
    "rgb(121, 189, 242)",
    "rgb(121, 167, 242)"
  ]
}
```
