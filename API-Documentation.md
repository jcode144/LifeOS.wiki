## Gemini

---

### Purpose
The Gemini API is used to give an AI summary of what tasks and habits need to be done for that given day.

---

### Request and Response Formats

Request Format:

- Header:
  - ```User-Agent```: ```{app name} - Android - {app version} - {app URL}```
- Parameters:
  - ```key```: A string representing your API key used to authenticate requests.

Response Format:

- The API returns a JSON object containing generated responses and metadata. Below is a partial example focusing on the data used by the app:
```
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "Rise and shine! Today brings clarity and countless chances to move your goals forward. Embrace the journey and make this day count."
          }
        ],
        "role": "model"
      },
      "finishReason": "STOP",
      "index": 0
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 37,
    "candidatesTokenCount": 25,
    "totalTokenCount": 362,
    "promptTokensDetails": [
      {
        "modality": "TEXT",
        "tokenCount": 37
      }
    ],
    "thoughtsTokenCount": 300
  },
  "modelVersion": "gemini-2.5-flash",
  "responseId": "wsTNaZn9H8y11MkPosmRqAU"
}
```
---

### API Endpoint

Method: POST
Base URL: ```https://generativelanguage.googleapis.com```

Path: ```/v1beta/models/gemini-2.5-flash:generateContent```

Query Parameter: ```?key={API_KEY} (used for authentication)```

Method: ```POST```

Full URL: ```https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={API_KEY}```

---

### Authentication:
API keys are hidden within a cloud function.
