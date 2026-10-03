
# AWS - Download Images from S3 Bucket

> Last Updated: October 3, 2026

- A **single image** can be downloaded directly from the AWS Console.
- To download **multiple images / a whole folder**, use the **AWS CLI**.

---

## 1. Install AWS CLI

Download and install from the official website: https://aws.amazon.com/cli/

Verify the installation:

```sh
aws --version
# Expected output: aws-cli/2.x.x Python/3.x.x Windows/...
```

---

## 2. Configure AWS CLI

```sh
aws configure
```

Enter the following when prompted (copy from AWS Console → IAM, or from the backend `.env` file):

```
AWS Access Key ID [None]: YOUR_ACCESS_KEY
AWS Secret Access Key [None]: YOUR_SECRET_KEY
Default region name [None]: ap-south-1
Default output format [None]: json
```

Verify the credentials:

```sh
aws sts get-caller-identity
```

Expected output:

```json
{
    "UserId": "AIDAXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-user"
}
```

---

## 3. Find the S3 Folder Path

S3 path format:

```
s3://<bucket-name>/<folder-path>/
```

**Example:** Bucket `jcnumeroapp` has a `public` folder containing `icon`, `hero`, `video` folders.
To download everything inside `icon`, the path is:

```
s3://jcnumeroapp/public/icon/
```

List the files in the folder:

```sh
aws s3 ls s3://jcnumeroapp/public/icon/

# List all files including subfolders
aws s3 ls s3://jcnumeroapp/public/icon/ --recursive
```

---

## 4. Download the Images

```sh
# Download the entire folder to a local folder
aws s3 cp s3://jcnumeroapp/public/icon/ ./local-folder/ --recursive

# OR use sync (skips files that are already downloaded)
aws s3 sync s3://jcnumeroapp/public/icon/ ./local-folder/

# Test first with --dryrun (shows what will be downloaded, downloads nothing)
aws s3 sync s3://jcnumeroapp/public/icon/ ./local-folder/ --dryrun
```

Download only specific image types:

```sh
aws s3 sync s3://jcnumeroapp/public/ ./images/ --exclude "*" --include "*.jpg" --include "*.jpeg" --include "*.png" --include "*.webp"
```

> `--exclude "*"` ignores everything first, then `--include` re-adds only the image extensions.

---

## 5. Delete Specific Images

Delete a single file:

```sh
Syntax:- aws s3 rm s3://<bucket>/<folder>/<file>
Example:- aws s3 rm s3://jcnumeroapporg/public/uat/icons/user.png
```

Delete multiple specific files at once:

```sh
aws s3 rm s3://jcnumeroapporg/public/uat/icons/ --recursive --exclude "*" --include "user.png" --include "aadhaar.png" --include "passport.png"
```

> `--exclude "*"` ignores everything first, then each `--include` whitelists only those files. Filenames are **case-sensitive** (`Bankname.png` ≠ `bankname.png`).

Windows CMD loop (handy for a long list of files):

```bat
for %f in (user.png aadhaar.png passport.png dl.png) do aws s3 rm s3://jcnumeroapporg/public/uat/icons/%f
```

> Use `%%f` instead of `%f` when running inside a `.bat` file.

Test first with `--dryrun` (shows what would be deleted, deletes nothing):

```sh
aws s3 rm s3://jcnumeroapporg/public/uat/icons/ --recursive --exclude "*" --include "user.png" --dryrun
```

---

## 6. Upload Files to S3

Upload a single file:

```sh
Syntax:- aws s3 cp <local-file-path> s3://<bucket>/<folder>/
Example:- aws s3 cp C:\Users\Azkar\Pictures\user.png s3://jcnumeroapporg/public/uat/icons/
```

Upload an entire local folder:

```sh
aws s3 cp C:\Users\Azkar\Pictures\icons\ s3://jcnumeroapporg/public/uat/icons/ --recursive

# OR use sync (skips files already identical in S3)
aws s3 sync C:\Users\Azkar\Pictures\icons\ s3://jcnumeroapporg/public/uat/icons/
```

Upload only specific file types:

```sh
aws s3 sync C:\Users\Azkar\Pictures\icons\ s3://jcnumeroapporg/public/uat/icons/ --exclude "*" --include "*.png" --include "*.webp"
```

Upload to a subfolder (created automatically):

```sh
aws s3 cp C:\Users\Azkar\Pictures\user.png s3://jcnumeroapporg/public/uat/icons/new-folder/
```

> S3 has no real "folders" — the path in the destination becomes the key prefix, so new folders are created on the fly.

---

## Quick Reference

| Task | Command |
|------|---------|
| Check AWS CLI installed | `aws --version` |
| Configure credentials | `aws configure` |
| Verify credentials | `aws sts get-caller-identity` |
| List files in folder | `aws s3 ls s3://bucket/folder/ --recursive` |
| Download folder | `aws s3 cp s3://bucket/folder/ ./local/ --recursive` |
| Sync folder | `aws s3 sync s3://bucket/folder/ ./local/` |
| Test before downloading | add `--dryrun` |
| Delete one file | `aws s3 rm s3://bucket/folder/file.png` |
| Delete specific files | `aws s3 rm s3://bucket/folder/ --recursive --exclude "*" --include "file.png"` |
| Upload one file | `aws s3 cp C:\local\file.png s3://bucket/folder/` |
| Upload folder | `aws s3 sync C:\local\folder\ s3://bucket/folder/` |