# Lab Sample Collection Identity Check Linux Docker Node.js, a small integration example

> Match the donor to the lab order at sample collection.

**Engine:** Liveness service, port 8093  
**Deployment:** On-premise Linux or Docker  
**Language:** JavaScript  
**SDK repo:** [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux)

## About the use case

Labs need a reliable link between a person and a sample. Print the match result on the collection label, not the photo.

## Files

- `server.js`
- `package.json`
- `Dockerfile`

## Run it

1. Run `npm install`.
2. Start the liveness service on port 8093 and activate it.
3. Run `node server.js`, or `FACE_SDK_URL=http://127.0.0.1:8093 node server.js`.

## How it works

```
Browser  ->  Backend (JavaScript, :8000)  ->  FaceOnLive service (:8093)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Troubleshooting

- **Error -19, image not suitable.** Send a clear, decodable JPEG with one face.
- **No authentication on the service.** Keep it on 127.0.0.1 or behind a gateway before exposing it.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8093` | Address of the on-premise service |
| `PORT` | `8000` | Port for this backend |

## Contributing

Corrections and small fixes are welcome. For SDK licensing questions, use the contact details in the organization profile.
