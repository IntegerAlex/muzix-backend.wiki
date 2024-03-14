#API Endpoints

## Description
This API provides endpoints for searching and streaming YouTube videos.

## Get video by session ID
### Summary
Get video by session ID

### Parameters
- `sessionId` (required, string): The session ID associated with the video

### Responses
- `200`: Video found
  - Content:
    ```json
    {
      "video": "string"
    }
    ```
- `404`: Video not found

## Search for YouTube videos
### Summary
Search for YouTube videos

### Parameters
- `searchTerm` (required, string): The term to search for
- `sessionId` (required, string): The session ID associated with the search

### Responses
- `200`: Search results
  - Content:
    ```json
    [
      {
        "videoId": "string",
        "title": "string",
        "description": "string",
        "thumbnailUrl": "string"
      }
    ]
    ```
- `404`: No videos found

## Stream YouTube video
### Summary
Stream YouTube video

### Parameters
- `videoId` (required, string): The ID of the video to stream
- `sessionId` (required, string): The session ID associated with the streaming

### Responses
- `200`: Stream successful
  - Content:
    ```json
    {
      "filePath": "string"
    }
    ```
- `404`: Video not found
