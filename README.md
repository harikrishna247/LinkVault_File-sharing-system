# 📁 LinkVault

A desktop file-sharing application built with Java Swing and AWS S3.  
Upload files to the cloud, manage them through a clean UI, and generate secure shareable links that auto-expire in 10 minutes.

---

## Features

- ⬆️ Upload files to AWS S3
- ⬇️ Download files from AWS S3
- 🗑️ Delete files from AWS S3
- 🔗 Generate secure presigned URLs (auto-expire in 10 mins)
- 📂 View all uploaded files with size and date
- 🖥️ Clean desktop UI built with Java Swing

---

## Tech Stack

| Technology | Usage |
|---|---|
| Java | Core language |
| Java Swing | Desktop UI |
| AWS S3 | Cloud file storage |
| AWS SDK v2 | S3 operations from Java |
| Maven | Dependency management |

---

## How It Works

1. Files are stored in a private AWS S3 bucket
2. Nobody can access the bucket directly
3. When you generate a link, AWS creates a temporary signed URL
4. Anyone with the link can download the file within 10 minutes
5. After 10 minutes the link expires automatically — file stays safe

---

## Setup

### 1. Clone the repo
git clone https://github.com/YOURUSERNAME/LinkVault.git

### 2. Add your AWS credentials
Create a file called `config.properties` in the root folder:
aws.accessKey=YOUR_ACCESS_KEY
aws.secretKey=YOUR_SECRET_KEY
aws.region=ap-southeast-2
aws.bucket=your-bucket-name

### 3. Run
Open in IntelliJ → Run Main.java

---

## AWS Setup Required

- An AWS account
- An S3 bucket
- An IAM user with AmazonS3FullAccess policy
- Access key and secret key from that IAM user

---

## Screenshots

_Add screenshots of your app here_

---

## Author

Your Name  
[LinkedIn](https://linkedin.com/in/yourprofile) | [GitHub](https://github.com/yourusername)
