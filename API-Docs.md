# API Documentation
- Host Address `http://xx.xxx.xx.xxx:8000/`

## End Points

### Posts
#### 1. Fetch All Posts

- Endpoint: `/posts`
- Method: `POST`
- Request:
  - `year`: Integer (Four-digit year)
  - `month`: Integer (Integer between 1 and 12)
- Request Examples:
```json
{
    "year": 2024,
    "month": 4,
}
```
- Response:
  - `posts`: Array[Object]  
     - `postId`: UUID
     - `year`: Integer
     - `month`: Integer
     - `date`: Integer
     - `day`: String
     - `emojiType`: String
- Response Examples:
```json
{
    "posts": [
           {
                "postId: "1604b772-adc0-4212-8a90-81186c57f598",
                "year": 2024,
                "month": 4,
                "date": 1,
                "day": "Sun,
                "emojiType": "Happy" 
           }
    ]
}
```

#### 2. Post Details
- Endpoint: `/posts/detail/{postId}`
- Method: GET
- Params:
  - `postId`: UUID
- Response:
  - `postId`: UUID
  - `year`: Integer
  - `month`: Integer
  - `date`: Integer
  - `day`: String
  - `emojiType`: String
  - `content`: String
  - `imageUrl`: String (optional)
- Response Examples
```json
{
    "postId": "1604b772-adc0-4212-8a90-81186c57f598",
    "year": 2024,
    "month": 4,
    "date": 1,
    "day": "Sun",
    "emojiType": "Happy",
    "content": "It was a good day!",
    "imageUrl": "/images/1604b772-adc0-4212-8a90-81186c57f598.png"
}
```
#### Create Post
- Endpoint: `/posts/create`
- Method: `POST`
- Request:
  - `year`: Integer
  - `month`: Integer
  - `date`: Integer
  - `day`: String
  - `emojiType`: String
  - `content`: String
  - `imageUrl`: String (optional)
- Request Example:
```json
{
    "year": 2024,
    "month": 4,
    "date": 1,
    "day": "Sun",
    "emojiType": "Happy",
    "content": "Feeling great today!",
    "imageUrl": "/images/upload.png"
}
```
- Response
  - `success`: Boolean
- Response Examples
```json
{
    "success": true
}
```
#### 4. Delete Post
- Endpoint: `/posts/delete`
- Method: `POST`
- Request:
  - `postId`: UUID
- Request Example:
```json
{
    "postId": "1604b772-adc0-4212-8a90-81186c57f598"
}
```
- Response:
  - success: Boolean
- Response Example:
```json
{
    "success": true
}
```
---
### Emojis

### Challenges