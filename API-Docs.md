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
     


### Emojis

### Challenges