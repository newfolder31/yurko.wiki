# Registration
## Fast registration

endpoint url:

> .../api/v0/registration/fast

Method: __POST__

### Content
```javascript
{
  "email": "test@mail.com",
  "password": "123456789",
  "firstName": "Иван",
  "lastName": "Иванов",
  "fathersName": "Иванович"
}
```

## Regular registration

endpoint url:

> .../api/v0/registration

Method: __POST__

### Content
```javascript
{
  "email": "test@mail.com",
  "password": "123456789",
  "firstName": "Иван",
  "lastName": "Иванов",
  "fathersName": "Иванович",
  "phone": "+380661234567",
  "building" : "1",
  "city": "Сумы",
  "street" : "Соборная"
}
```

# Authorization
## Login

endpoint url:

> .../api/v0/login

Method: __POST__

### Content
```javascript
{
  "email": "test@mail.com",
  "password": "123456789"
}
```

## Logout

endpoint url:

> .../api/v0/logout

Method: __POST__