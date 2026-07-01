# Tubely Backend

A backend for a simple video hosting platform built while completing the **Boot.dev File Storage & S3 in Go** course.

This repository serves as a learning project where I explored file storage, media processing, and cloud services using Go and AWS.

## Topics Covered

- Building REST APIs in Go
- Handling multipart file uploads
- Local file storage
- Uploading objects to Amazon S3
- Serving content through Amazon CloudFront
- Working with AWS IAM permissions and policies
- Validating file types using MIME types
- Video processing with FFmpeg
- Extracting video metadata with FFprobe
- MP4 fast-start optimization
- Cache-control and cache-busting strategies
- Working with SQLite for metadata storage
- Generating unique object keys and file names

## Technologies Used

- Go
- SQLite
- Amazon S3
- Amazon CloudFront
- AWS IAM
- FFmpeg / FFprobe
- JWT Authentication

## Architecture

```text
Browser
   │
   ▼
Go API
   ├── SQLite (metadata)
   ├── Local filesystem (thumbnails)
   └── Amazon S3 (videos)
            │
            ▼
      Amazon CloudFront
```

## Running Locally

```bash
git clone https://github.com/<your-username>/tubely-backend.git
cd tubely-backend

go mod download
go run .
```

## Course Information

This project was completed as part of the **Boot.dev File Storage & S3 in Go** course. The code in this repository represents my implementation of the exercises and serves as a record of the concepts and technologies I learned throughout the course.
