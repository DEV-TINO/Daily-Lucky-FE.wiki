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
                "postId": "1604b772-adc0-4212-8a90-81186c57f598",
                "year": 2024,
                "month": 4,
                "date": 1,
                "day": "Sun",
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
#### 3. Create Post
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
#### 1. List Emojis
- Endpoint: `/emojis`
- Method: `GET`
- Response:
  - `emojis`: Array[Object]
  - `emojiType`: String
  - `emojiUrl`: String
- Response Examples
```json
{
    "emojis": [
        {
            "emojiType": "Happy",
            "emojiUrl": "/emojis/happy.png"
        },
        {
            "emojiType": "Sad",
            "emojiUrl": "/emojis/sad.png"
        }
    ]
}
```
---

### Challenges
#### 1. Create Challenge
- Endpoint: `/challenges/create`
- Method: `POST`
- Request:
  - `challengeTitle`: String
  - `challengeContents`: String
  - `startDate`: Date
  - `endDate`: Date
- Request Examples:
```json
{
    "challengeTitle": "Step Count Challenge",
    "challengeContents": "Reach 10,000 steps daily for a week",
    "startDate": "2024-05-01",
    "endDate": "2024-05-07"
}
```
- Response:
  - `success`: Boolean
- Response Examples
```json
{
    "success": true
}
```
#### 2. List Challenges
- Endpoint: `/challenges`
- Method: `GET`
- Response:
  - `challenges`: Array[Object]
    - `challengeId`: UUID
    - `challengeTitle`: String
    - `challengeContents`: String
    - `startDate`: Date
    - `endDate`: Date
    - `active`: Boolean
- Response Examples:
```json
{
    "challenges": [
        {
            "challengeId": "f30985cc-e36c-49d3-acc1-e6ee9e243b0a",
            "challengeTitle": "Water Drinking Challenge",
            "challengeContents": "Drink at least 2 liters of water daily",
            "startDate": "2024-05-01",
            "endDate": "2024-05-07",
            "active": true
        }
    ]
}
```
#### 3. Select Challenge
- Endpoint: `/challenges/select/{challengeId}`
- Method: `GET`
- Params:
  - `challengeId`: UUID
- Response:
  - `challengeId`: UUID
  - `challengeTitle`: String
  - `challengeContents`: String
  - `startDate`: Date
  - `endDate`: Date
  - `active`: Boolean
- Response Example:
```json
{
    "success": true
}
```
#### 4. Find Selected Challenge
- Endpoint: `/challenges/select`
- Method: `GET`
- Response:
  - `success`: Boolean
- Response Example:
```json
{
    "challengeId": "f30985cc-e36c-49d3-acc1-e6ee9e243b0a",
    "challengeTitle": "Water Drinking Challenge",
    "challengeContents": "Drink at least 2 liters of water daily",
    "startDate": "2024-05-01",
    "endDate": "2024-05-07",
    "active": true
}
```
#### 5. Delete Challenge
- Endpoint: `/challenges/delete`
- Method: `POST`
- Request:
  - `challengeId`: UUID
- Request Example:
```json
{
    "challengeId": "f30985cc-e36c-49d3-acc1-e6ee9e243b0a"
}
```
- Response:
  - `success`: Boolean
- Response Example:
```json
{
    "success": true
}
```

