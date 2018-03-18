**All routes fall under /api/v[version_number]**

## POST /menus

Uploads a new menu to the system. This route will check if data was sent correctly, save the menu metadata into a cloudant database and store the document in google drive, the link to download the document will be stored in the database as well.

**Data Params:**
```
{
    restaurant_name: [string],
    address: {
        street: [string],
        number: [integer],
        complement: [string],
        state: [string]
    },
    file: [binary]
}
```
**Success Response:**

**Code:** 200 OK

**Body:**
```
{
    success: True,
    message: "The file was successfuly uploaded into the system"
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Body:**
```
{
    success: False,
    message: [string]
}
```


## GET /menus/:id

Retrieves the menu with the specified id. The file itself won't be retrieved, but it's box url will. The ocr will be an empty string ("") if this menu itme has not been processed yet, or contain the ocr output otherwise.

**Success Response:**

**Code:** 200 OK

**Body:**
```
{
    restaurant_name: [string],
    address: {
        street: [string],
        number: [integer],
        complement: [string],
        state: [string]
    },
    file_url: [string],
    ocr: [string]
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Body:**
```
{
    success: False,
    message: [string]
}
```

## POST /menus/:id/ocr

Generates a new ocr for the menu specified by id, no data body is needed for this request

**Success Response:**

**Code:** 200 OK

**Body:**
```
{
    restaurant_name: [string],
    address: {
        street: [string],
        number: [integer],
        complement: [string],
        state: [string]
    },
    file_url: [string],
    ocr: [string]
}
```

**Error Response:**

**Code:** 500 Internal Server Error

**Body:**
```
{
    success: False,
    message: [string]
}
```