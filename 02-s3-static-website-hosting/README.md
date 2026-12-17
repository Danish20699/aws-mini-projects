# Lab 02: Static Website Hosting on Amazon S3 (Zero EC2 VM)

Hosted the compiled React (`dist/`) frontend on Amazon S3 Static Website Hosting in `ap-southeast-2` without provisioning any VM, SSH key, or Nginx server.

## Steps Followed
1. Built production static assets locally (`npm run build` -> `dist/index.html` + `dist/assets/`).
2. Created S3 bucket `danish-portfolio-web-2026` (`ap-southeast-2`) with **ACLs disabled** and **Block all public access = Off**.
3. Uploaded the contents inside `dist/` (`index.html` and `assets/`) directly to the bucket root.
4. Enabled **Static website hosting** (`Index document: index.html`, `Error document: index.html` for SPA routing).
5. Applied public read access via [`bucket-policy.json`](./bucket-policy.json).

## Key Architectural Takeaway
- S3 serves static frontend assets (`HTML`, `CSS`, `JS`) globally with zero server maintenance, **but cannot run backend runtimes or databases** (FastAPI / PostgreSQL).
- Opening the S3 site rendered the DEVSPACE React UI cleanly and triggered a `Failed to fetch` toast because `VITE_API_URL` pointed to `http://localhost:8000` — demonstrating why full-stack cloud deployments pair **S3 (+ CloudFront)** for the frontend with **EC2 / ALB + RDS** for the backend and database.

## Screenshots

![DEVSPACE frontend live on AWS S3](./screenshots/02-s3-live.jpg)
