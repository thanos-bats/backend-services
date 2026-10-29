# Realtime Classification Controller

Classifies the chat text extracted from the screenshots attached to a message as `hate-speech` or `no-hate-speech`.

The controller only looks at images. Call it only when the message has at least one image attached.

## How to call it

Two steps: get a token, then send the message.

Base URL: `https://dev1.m4d.iti.gr/koban/dev`

The `/dev` part is temporary. After the controller is deployed on the server, the base URL will be `https://dev1.m4d.iti.gr/koban`.

### Step 1: get a token

```
POST {base}/text_analysis/token
Content-Type: application/x-www-form-urlencoded
```

| Field | Value |
|---|---|
| `grant_type` | `client_credentials` |
| `client_id` | your client id |
| `client_secret` | your client secret |

```bash
curl -X POST "https://dev1.m4d.iti.gr/koban/dev/text_analysis/token" \
  -d grant_type=client_credentials \
  -d client_id=YOUR_CLIENT_ID \
  -d client_secret=YOUR_CLIENT_SECRET
```

The response contains `access_token` and `expires_in` (seconds). Reuse the token until it expires.

### Step 2: send the message

```
POST {base}/text_analysis/realtime_hatespeech
Authorization: Bearer <access_token>
Content-Type: application/json
```

```bash
curl -X POST "https://dev1.m4d.iti.gr/koban/dev/text_analysis/realtime_hatespeech" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @api_contract/request.sample.json
```

## Request

One message, with its text and image attachments in `content`.

```json
{
  "id": "1d2e3f40-aa11-4b22-9c33-5566778899aa",
  "role": "user",
  "content": [
    { "type": "text", "text": "two screenshots from the same group chat" },
    {
      "type": "image",
      "source": { "mediaId": "1111aaaa/raw", "mimeType": "Image" },
      "chat": "[{'message': 'why are you even in this group', 'sender': 'Other', 'time': '10:01'}, {'message': 'nobody wants you here', 'sender': 'Other', 'time': '10:02'}, {'message': 'i did not do anything', 'sender': 'Me', 'time': '10:03'}]"
    },
    {
      "type": "image",
      "source": { "mediaId": "2222bbbb/raw", "mimeType": "Image" },
      "chat": "[{'message': 'just leave already', 'sender': 'Other', 'time': '10:04'}, {'message': 'everyone is laughing at you', 'sender': 'Other', 'time': '10:05'}, {'message': 'please stop', 'sender': 'Me', 'time': '10:06'}]"
    }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | no | Returned unchanged in the response. |
| `content[].type` | yes | `text` or `image`. Only `image` items are classified. |
| `content[].source.mediaId` | yes, for images | Identifies the image. |
| `content[].chat` | yes, for images | The conversation extracted from the screenshot. |

Format of `chat`: a list of messages, each with `message`, `sender` and `time`.

```
[{'message': 'nobody wants you here', 'sender': 'Other', 'time': '10:02'}, {'message': 'please stop', 'sender': 'Me', 'time': '10:03'}]
```

It can be sent as a string holding the list (as above) or as a JSON array. Only `message` is classified; `sender` and `time` are ignored.

Other fields (`caption`, `ocr`, ...) are accepted and ignored.

When a message has several images, all their chats are joined in order and classified together as one conversation.

## Response

`200 OK`: one result for the whole message.

```json
{
  "id": "1d2e3f40-aa11-4b22-9c33-5566778899aa",
  "class": "hate-speech",
  "confidence_score": 0.8233574067287723
}
```

| Field | Notes |
|---|---|
| `id` | The `id` from the request. |
| `class` | `hate-speech` or `no-hate-speech`. |
| `confidence_score` | Between 0 and 1. |

> The real model is not connected yet. Until it is, the controller returns one of the two classes at random, with a random score.

## Errors

Errors come back as `{ "detail": "<message>" }`.

| Status | Message | Meaning |
|---|---|---|
| 400 | `No image attached.` | The message has no image. |
| 400 | `No chat analysis found for the attached image(s).` | There are images, but none has a usable `chat`. |
| 401 | `Missing or invalid Authorization header.` | No token was sent. |
| 401 | `Invalid Keycloak token: ...` | The token is wrong or expired. Get a new one. |
| 502 | `Error calling the hate speech detection service: ...` | The model failed or returned an unexpected answer. |

If only some of the images have a `chat`, the ones without are skipped and the rest are classified.

## Run it

```bash
docker compose up -d --build
```

The controller listens on port `4041`. It needs the `koban` Docker network and access to the central Keycloak on dev1.

## Logs

```bash
docker logs -f realtime_classification_ctrl
```

Each request is logged between a blank line and a dashed line: what was received, what was sent to the model, what the model answered, and what was returned. Timestamps are in UTC.

## Contracts

The `api_contract/` folder has the schema and a sample for the request and the response of this API.

The `model_contract/` folder has the schema and a sample for what the controller sends to the hate speech model and what it expects back.
