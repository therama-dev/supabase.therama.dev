# Supabase Edge Functions (`supabase.therama.dev`)

A collection of 25 Deno/TypeScript Supabase Edge Functions and SQL migrations powering storage, billing metrics, project/deployment tracking, GitHub automation, and portfolio APIs.

## Tech Stack

- **Runtime:** [Supabase Edge Functions](https://supabase.com/docs/guides/functions) (Deno + TypeScript)
- **Database:** Supabase PostgreSQL (with SQL migrations in `supabase/migrations/`)
- **Cloud / Integrations:** AWS S3 & CloudWatch (`@aws-sdk/client-s3`, `@aws-sdk/client-cloudwatch`), GitHub API, Resend, Pexels, Pixabay, Flickr

## Available Edge Functions

### Cloud Storage & S3 File Management
- **`create-root-folder`** — Initializes a user's root folder in S3 and the database
- **`create-folder`** — Creates nested folders in S3 and records metadata
- **`upload-files`** — Uploads authenticated user files to S3
- **`download-file`** — Streams or downloads files from S3
- **`fetch-files-folders`** — Lists files and folders for a given directory
- **`fetch-folder-structure`** — Retrieves the hierarchical folder tree
- **`get-folder-properties`** — Returns folder metadata and S3 size/object counts
- **`rename-object`** — Renames files or folders in S3 and updates database records
- **`generate-s3-url-download`** — Generates presigned S3 URLs for file downloads
- **`generate-s3-url-preview`** — Generates user-scoped presigned S3 URLs for file previews
- **`get-s3-file`** — Resolves read-only S3 file URLs

### S3 Billing & Metrics
- **`s3-billing-metrics`** — Collects AWS S3 & CloudWatch billing metrics across buckets/regions and stores them in `public.s3_billing_metrics`
- **`get-s3-billing-logs`** — Queries stored S3 billing metrics with optional bucket and date-range filters

### Project & Deployment Management
- **`get-projects`** — Retrieves project listings
- **`get-project-statuses`** — Fetches project status definitions
- **`update-project-version`** — Updates project version and status
- **`get-deployment-history`** — Retrieves deployment history for projects
- **`log-deployment`** — Logs deployment events

### GitHub Integration
- **`github-webhook-workflow`** — Handles GitHub `workflow_run` webhook events and archives payloads to S3
- **`github-get-all-logs`** — Aggregates GitHub Actions workflow logs and repository stats via the GitHub API

### Image & Word Services
- **`random-word-image`** — Generates random words and fetches matching images from Pexels, Pixabay, and Flickr
- **`get-image-sources`** — Returns configured image source providers

### Communication & Utilities
- **`send-contact-email`** — Sends contact form emails via Resend
- **`get-social-links`** — Retrieves social media links
- **`get-table-rows`** — Fetches rows from a specified Supabase table

## Setup & Environment Variables

Configure the required secrets in your Supabase project (depending on which functions you deploy):

- **Supabase:** `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
- **AWS S3 (Storage):** `AWS_REGION_Clounotes_Bucket`, `S3_BUCKET_Cloudnotes_Bucket`, `S3_WRITE_ACCESS_KEY_ID_Clounotes_Bucket`, `S3_WRITE_SECRET_ACCESS_KEY_Clounotes_Bucket`, `AWS_REGION`, `S3_BUCKET_NAME`, `AWS_ACCESS_KEY_ID_READONLY`, `AWS_SECRET_ACCESS_KEY_READONLY`
- **AWS Metrics:** `AWS_ACCESS_KEY_ID_METRICS`, `AWS_ACCESS_KEY_METRICS`
- **GitHub:** `GITHUB_ORG`, `GITHUB_PAT`, `AWS_REGION_GITHUB_WEBHOOK`, `S3_BUCKET_NAME_GITHUB_WEBHOOK`, `S3_WRITE_ACCESS_ATTACHMENTS_BUCKET_KEY_ID`, `S3_WRITE_ACCESS_ATTACHMENTS_BUCKET_KEY`
- **External APIs:** `RESEND_API_KEY`, `PEXELS_API_KEY`, `PIXABAY_API_KEY`, `FLICKR_API_KEY`

## Local Development & Deployment

```bash
# Start local Supabase stack
supabase start

# Serve functions locally
supabase functions serve

# Deploy edge functions
supabase functions deploy
```

## License

MIT License — see [LICENSE](LICENSE) for details.
