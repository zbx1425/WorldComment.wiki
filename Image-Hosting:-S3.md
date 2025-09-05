# Use S3-compatible Bucket to Host Image

Supported since version 0.5.0. This will allow exhibiting screenshots on a website.

Amazon S3, Cloudflare R2, and other S3-compatible services (e.g. OSS, COS) are supported.

## Example config
```json
{
  "imageUploadConfig": [
    {
      "service": "s3PreSigned",
      "s3Endpoint": "https://xxxxxxxx.r2.cloudflarestorage.com",
      "s3Bucket": "my-bucket",
      "s3Region": "auto",
      "s3AccessKeyId": "xxxxxxxx",
      "s3SecretAccessKey": "xxxxxxxx",
      "cdnBaseUrl": "https://my-bucket.cdn.zulubox.me",
      "pathFormat": "{y}{m}/{d}/{uniqid}-sender-{initiatorName}"
    }
  ],
  ...
}
```

## Security

WorldComment generates [PreSigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/) on the server and sends them to the client for uploads. This ensures credentials are never exposed to the client, and binary data is uploaded directly to bucket without consuming server bandwidth.

## Configuration Options

- **`service`**  
  Set to `"s3PreSigned"`.

- **`s3Endpoint`** (Optional)  
  The endpoint of your S3-compatible storage provider, without the bucket name. For Cloudflare R2, this will look like:  
  `https://<account-id>.r2.cloudflarestorage.com`  
  If not specified, AWS's endpoint will be used.

- **`s3Bucket`**  
  The name of the bucket where uploads will be stored.  

- **`s3Region`**  
  The storage region identifier. For Cloudflare R2, use `"auto"`. For AWS S3 or other providers, specify the correct region code (e.g., `"us-east-1"`).  

- **`s3AccessKeyId`**  
  The access key ID with permission to generate PreSigned URLs.  

- **`s3SecretAccessKey`**  
  The secret key paired with the access key ID.  

- **`cdnBaseUrl`**  
  The public base URL from which uploaded files will be served, typically pointing to your CDN.  
  Example: `https://my-bucket.cdn.example.com`  

- **`pathFormat`**  
  Defines the object key (path/filename) format for uploaded files, without the extension. Path placeholders are supported.

- **`cdnImageTransform`** (Optional)  
  The URL path to your CDN provider’s image transformation or resizing endpoint. Path placeholders are supported.  
  **If not specified:** WorldComment generates a thumbnail locally and uploads both the original image and the thumbnail.  
  **If specified:** WorldComment skips thumbnail uploads and relies on your CDN to handle image resizing.  
  Be sure to review your CDN provider’s pricing before enabling this feature.  
  Example (Cloudflare): "/cdn-cgi/image/width={thumbWidth}/{path}"

## Path Placeholders

- **`{initiator}`**  
  The account UUID of the comment initiator.  

- **`{initiatorName}`**  
  The display name of the comment initiator, or "anonymous".   

- **`{thumbWidth}`**  
  The width of the thumbnail image that WorldComment prefers.  

- **`{quality100}`**  
  The thumbnail quality as an integer percentage (e.g., `85`).  

- **`{quality1}`**  
  The thumbnail quality as a decimal between `0.00` and `1.00`.  

- **`{path}`**  
  The full object path relative to the bucket, without leading slash.  

- **`{Y}`**  
  Four-digit year (e.g., `2025`).  

- **`{y}`**  
  Two-digit year (e.g., `25`).  

- **`{m}`**  
  Two-digit month (01–12).  

- **`{d}`**  
  Two-digit day of the month (01–31).  

- **`{timestamp}`**  
  Current UNIX timestamp (seconds since epoch).  

- **`{filename}`**  
  The original filename extracted from the upload path.  

- **`{uniqid}`**  
  A randomly generated unique identifier. Format identical with PHP's implementation.  
