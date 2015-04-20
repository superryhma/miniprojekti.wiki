# GET /api/references/

## RESPONSE 200

```json
{
  "success": true,
  "references": [
    {
      "id": 16,
      "name": "MSAM",
      "url": "/api/references/16",
      "created_at": "2015-03-31T17:09:27Z",
      "updated_at": "2015-03-31T17:22:47Z",
      "type": "book",
      "fields": {
        "author": "Matti",
        "title": "Sammakkokirja",
        "year": "2013",
        "publisher": "Otava",
        "pages": "512"
      },
      "tags": [
        "suomi"
      ]
    }
  ]
}
```

# GET /api/references/:id

## RESPONSE 200

```json
{
  "id": 16,
  "name": "MSAM",
  "url": "/api/references/16",
  "success": true,
  "created_at": "2015-03-31T17:09:27Z",
  "updated_at": "2015-03-31T17:22:47Z",
  "type": "book",
  "fields": {
    "author": "Matti",
    "title": "Sammakkokirja",
    "year": "2013",
    "publisher": "Otava",
    "pages": "512"
  },
  "tags": [
    "suomi"
  ]
}
```

## RESPONSE 404

```json
{
  "success": false,
  "error": "404 Not Found",
  "description": "Reference not found"
}
```

# DELETE /api/references/:id

## RESPONSE 200

```json
{
  "success": true
}
```

## RESPONSE 404

```json
{
  "success": false,
  "error": "404 Not Found",
  "description": "Reference not found"
}
```

# POST /api/references/

## REQUEST

```json
{
  "type": "article",
  "name": "AB",
  "fields": {
    "author": "A",
    "title": "B",
    "year": 2015,
    "volume": 1,
    "pages": 13
  },
  "tags": [
    "cool", "stuff"
  ]
}
```

## RESPONSE 200

```json
{
  "success": true,
  "url": "/api/references/32",
  "id": 32
}
```

## RESPONSE 400

```json
{
  "success": false,
  "error": "400 Bad Request",
  "description": "missing field author"
}
```

# GET /api/types

## RESPONSE 200

```json
{
  "success": true,
  "types": [
    {
      "name": "article",
      "required": ["author", "title", "journal", "year", "volume"],
      "optional": ["number", "pages", "month", "note", "key"]
    },
    {
      "name": "book",
      "required": ["author", "title", "year", "publisher"],
      "optional": ["volume", "series", "address", "edition", "month", "note", "key"]
    }
  ]
}
```