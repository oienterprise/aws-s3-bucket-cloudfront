# AWS Static Website — S3, CloudFront & Route 53

I built and deployed a production-style static website on AWS:

- **Amazon S3** hosts the website files
- **Amazon CloudFront** delivers them globally over HTTPS with caching
- **Amazon Route 53** provides DNS for the custom domain
- **AWS Certificate Manager (ACM)** provides the TLS certificate

**Live site:** https://aws.oissa.dev

![Live homepage](screenshots/01-live-homepage.png)

## Architecture

```text
Visitor
   |
   |  https://aws.oissa.dev
   v
Route 53 hosted zone (aws.oissa.dev)
   |
   |  A record (Alias)
   v
CloudFront distribution  ----  ACM TLS certificate
   |
   |  HTTP origin request
   v
S3 bucket static website endpoint
   |
   +-- index.html
   +-- error.html
```

My root domain `oissa.dev` is registered and managed in Cloudflare. Only the `aws` subdomain is delegated to Route 53, so the main domain is untouched.

## What I built

| Component | Configuration |
|---|---|
| S3 bucket | `static-website-3000` in Europe (Stockholm), `eu-north-1` |
| Website files | `index.html` (homepage), `error.html` (custom 404 page) |
| Static website hosting | Enabled, index document `index.html`, error document `error.html` |
| Bucket policy | Public `s3:GetObject` so the website endpoint can serve the files |
| CloudFront origin | S3 **website endpoint** (not the REST endpoint) |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed HTTP methods | GET, HEAD |
| Cache policy | Managed-CachingOptimized |
| Default root object | `index.html` |
| WAF | Not enabled (avoided unnecessary cost) |
| Custom domain | `aws.oissa.dev` added as a CloudFront alternate domain name |
| TLS certificate | ACM certificate for `aws.oissa.dev`, created through CloudFront |
| DNS | Route 53 public hosted zone for `aws.oissa.dev`, A Alias record to CloudFront |

## Repository structure

```text
.
├── index.html      # Homepage
├── error.html      # Custom 404 page
├── README.md
└── screenshots/    # Evidence screenshots
```

## Step 1 — Create the S3 bucket and upload the site

1. In the AWS Console, I opened **S3** and choose **Create bucket**.
2. Name the bucket `static-website-3000` and select **Europe (Stockholm) eu-north-1**.
3. Untick **Block all public access** and acknowledge the warning. This only *allows* public access; the bucket policy in Step 2 is what actually grants it.
4. Create the bucket and upload `index.html` and `error.html`.

![Block Public Access turned off](screenshots/02-block-public-access-off.png)

## Step 2 — Make the objects publicly readable

In the bucket's **Permissions** tab, I added this bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::static-website-3000/*"
    }
  ]
}
```

How to read it:

- **Effect: Allow** — grant permission
- **Principal: `*`** — anyone
- **Action: `s3:GetObject`** — read/download objects only
- **Resource: `.../*`** — every object in the bucket

This is required because the CloudFront origin is the S3 *website endpoint*, which only serves publicly readable objects. In a production setup without website-endpoint features, the more secure pattern is a private bucket with CloudFront Origin Access Control (OAC).

![Bucket policy](screenshots/03-bucket-policy.png)

## Step 3 — Enable static website hosting

1. I opened the bucket's **Properties** tab.
2. Scroll to **Static website hosting** and choose **Edit**.
3. Select **Enable** and **Host a static website**.
4. Set the index document to `index.html` and the error document to `error.html`.
5. Save and copy the **Bucket website endpoint**.

Opening the website endpoint in a browser confirms the bucket is serving the homepage, and visiting a made-up path such as `/randompage` confirms the custom error page.


## Step 4 — Create the CloudFront distribution

1. I opened **CloudFront** and chose **Create distribution**.
2. For the origin domain, paste the S3 **website endpoint** (it contains `s3-website`). Do not select the bucket from the dropdown, as that uses the REST endpoint and loses website-hosting behaviour such as the error document.
3. Set the origin protocol to **HTTP only**. S3 website endpoints do not support HTTPS; CloudFront still gives visitors HTTPS.
4. Viewer protocol policy: **Redirect HTTP to HTTPS**.
5. Allowed HTTP methods: **GET, HEAD**.
6. Cache policy: **Managed-CachingOptimized**, which supports compression (Gzip/Brotli).
7. Leave WAF disabled to avoid extra cost.
8. Default root object: `index.html`.
9. Create the distribution and wait for it to deploy.

![CloudFront cache policy](screenshots/04-cloudfront-cache-policy.png)

![CloudFront settings](screenshots/05-cloudfront-settings.png)

## Step 5 — Delegate the subdomain to Route 53

My domain `oissa.dev` lives in Cloudflare, and Cloudflare-registered domains must keep Cloudflare nameservers. Instead of moving the whole domain, only the subdomain is delegated:

1. In **Route 53**, I created a **public hosted zone** for `aws.oissa.dev`.
2. Copy the four **NS** values from the hosted zone.
3. In Cloudflare DNS for `oissa.dev`, I added four **NS** records:
   - Name: `aws`
   - Content: one Route 53 nameserver per record

This tells the internet: "for `aws.oissa.dev`, ask Route 53." Everything else on `oissa.dev` stays on Cloudflare.

![Route 53 hosted zone](screenshots/06-route53-hosted-zone.png)

![Adding an NS record in Cloudflare](screenshots/07-cloudflare-add-ns-record.png)

![NS delegation records in Cloudflare](screenshots/08-cloudflare-ns-records.png)

## Step 6 — Add the custom domain and TLS certificate

I learned CloudFront requires ACM certificates to be in **US East (N. Virginia), us-east-1**. This AWS project is assigned to Europe (Stockholm), so opening ACM in us-east-1 was blocked with a "Region unavailable" message.

My workaround was to let CloudFront create the certificate:

1. I opened the CloudFront distribution and chose **Add domain** / **Manage domains and certificate**.
2. Enter `aws.oissa.dev` (exactly once — adding it twice causes a "This domain is already in the list" error).
3. CloudFront creates/selects an ACM certificate covering the domain.
4. Save the changes and wait for the distribution to redeploy.

![AWS Certificate Manager](screenshots/09-certificate-manager.png)

![Custom domain and certificate in CloudFront](screenshots/10-cloudfront-domain-certificate.png)

![Domain and certificate updated](screenshots/11-cloudfront-domain-updated.png)

## Step 7 — Point Route 53 at CloudFront

1. In the Route 53 hosted zone for `aws.oissa.dev`, I chose **Create record**.
2. Leave the record name blank (the zone itself is the subdomain).
3. Record type: **A**.
4. Enable **Alias** and select **Alias to CloudFront distribution**, then choose the distribution.
5. Create the record.

An Alias record is used instead of a CNAME because it points directly at the AWS resource and works at the top of the hosted zone.


## Testing

| Test | Expected result | Result |
|---|---|---|
| Visit `https://aws.oissa.dev` | Homepage loads with a valid certificate | Passed |
| Visit `http://aws.oissa.dev` | Redirects to HTTPS | Passed |
| Visit `https://aws.oissa.dev/randompage` | Custom 404 page from `error.html` | Passed |
| Confirm CloudFront is serving | Response comes via CloudFront (`X-Cache` / `Via` headers) | Passed |
| Caching test | Edited page appears only after cache invalidation | Passed |



### Caching / invalidation test

1. I edited `index.html` (the headline was changed to "Hello again from the cloud.").
2. I re-uploaded it to the bucket using the **same filename**, overwriting the old object.
3. I refreshed the site — CloudFront may still serve the old cached copy.
4. In CloudFront, I opened **Invalidations**, chose **Create invalidation**, entered `/*`, and created it.
5. After about a minute, I refreshed — the updated headline appears.

This proved to me that CloudFront caches content at the edge and that invalidations force it to fetch the latest version from S3.

![Updated index.html upload succeeded](screenshots/12-updated-file-upload.png)


## Problems I solved along the way

- **Region lock:** The AWS project is assigned to `eu-north-1`, so ACM in `us-east-1` was unavailable. Creating the certificate through CloudFront's Add domain flow handled the region requirement automatically.
- **Domain on Cloudflare:** Cloudflare-registered domains cannot use Route 53 nameservers, so the `aws` subdomain was delegated with NS records instead of moving the whole domain.
- **Duplicate domain error:** `aws.oissa.dev` was accidentally added twice in CloudFront; removing one entry fixed the save error.
- **Public access vs bucket policy:** Unticking Block Public Access only allows public access — the bucket policy is what grants read permission.
- **Website endpoint vs REST endpoint:** The CloudFront origin must be the S3 website endpoint for the index/error document behaviour to work.

## Cost notes

- S3 storage and requests for two small HTML files: negligible.
- CloudFront: within/near free-tier usage for a small test site.
- ACM public certificate: free.
- Route 53 hosted zone: about **$0.50/month** while it exists.
- WAF was intentionally not enabled to avoid extra charges.

## Cleanup

If I want to remove everything and stop charges, I would:

1. Delete the Route 53 A Alias record, then delete the hosted zone.
2. Remove the four NS records named `aws` in Cloudflare.
3. Disable the CloudFront distribution, wait for it to deploy, then delete it.
4. Empty and delete the S3 bucket.

## What I learned

- S3 can host static websites directly, but on its own it has no HTTPS on a custom domain.
- CloudFront adds HTTPS, global caching, compression and a custom domain in front of S3.
- ACM certificates for CloudFront must live in `us-east-1`, regardless of where the bucket is.
- DNS can be split: a subdomain can be delegated to a different DNS provider with NS records.
- Route 53 Alias records point a name directly at AWS resources such as CloudFront.
- Cached content does not update instantly; invalidations are how you force CloudFront to refresh.
