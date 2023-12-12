# Server-side Configs

Configuration file is located at `config/world-comment.json`, with its contents like:

```json
{
  "imageUploadConfig": [
    "imgloc: chv_WdW_xxxxxxxx;",
    "lsky: https://example.domain/api/v1/upload: 1|xxxxxxxx;"
  ],
  
  "syncRole": "host",
  "redisUrl": "redis://localhost:6379",
  
  "uplinkUrl": "https://example.domain/teacon2023/subnoteica_uplink.php",
  "uplinkAuthKey": "xxxxxxxxx"
}
```

All fields are optional, just omit the ones you don't need.


## Setting up Image Hosting

- `imageUploadConfig`: Image upload configuration. **You need to configure this on the server or in your single-player instance in order to be able to attach screenshots to comments.**  
  A string or an array of strings describing the image hosting services to use. When multiple are specified, they are tried one by one by the client.  
  - `smms: <API Key>;`  
    Uploading to https://smms.app . Sign up an account there to obtain an API key.
  - `imgloc: <API Key>;`  
    Uploading to https://imgloc.com . Sign up an account there to obtain an API key.
  - `lsky: <API URL>: <API Key>;`  
    Uploading to a self-hosted Lsky Pro instance (https://github.com/lsky-org/lsky-pro). See their documentation for installation and API key configs.
  - I plan to support Imgur but that's not done yet.
  - I plan to support storing them directly on the server, but that's not done yet.  
    This is due to WorldComment being primarily designed for multi-player servers, and I'm concerned that sending pictures over Minecraft game connection might take too much bandwidth and lag gameplay.
 

## (Advanced) Redis Synchronization

- `syncRole`: For syncing comments between multiple servers over Redis. Created for Teacon 2023 where they have a distributed configuration with lots of servers load-balanced through Bungeecord.
  - `host`: This server is the host, where comments are stored.
  - `subordinate`: This server does not store comments in its save file, but instead syncs them from and to the host.
- `redisUrl`: The URL of the Redis server (in Lettuce way) to use for syncing comments.


## (Advanced) HTTP Webhook Uplink

- `uplinkUrl`: The URL of the uplink script to use for syncing comments to a web server, in a webhook-ish fashion. If `syncRole` is used, each comment would be only sent once by the host server.  
  This is used for syncing comments to a web server, so that they can be displayed on a website.  
  The script will receive POST requests with a body like this:
  ```json
    {
      "id": 1166045306574225400,
      "timestamp": 1698077265000,
      "level": "minecraft:overworld",
      "location": [0, 0, 0],
      "initiator": "00000000-0000-0000-0000-000000000000",
      "initiatorName": "",
      "messageType": 1,
      "message": "希望国产社区越来越好！！！！！！！！",
      "image": {
        "url": "",
        "thumb": ""
      },
      "like": 0,
      "deleted": false
    }
  ```
  The request will have an `Authorization` header with a value like `NEX-HMAC-SHA1 Signature=xxxxxxxx`, with the value being the SHA1 HMAC of the request body with the `uplinkAuthKey` as the key, encoded in Base64.
- `uplinkAuthKey`: The key to use for the HMAC signature of the uplink request. This is used to prevent unauthorized access to the uplink script.


## Environment variables

Alternatively, all config items can also be set with environment variables. For instance, `imageUploadConfig` can be set with `SUBNOTEICA_IMAGE_UPLOAD_CONFIG`. This can be useful if you are spinning up servers with Kubernetes.
