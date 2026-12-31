# MongoDB Backup and S3 Restore Runbook

## Scope
Reference procedure for the Expense Tracker's MongoDB backup workflow. Confirm the actual database name, backup script, S3 bucket, IAM permissions, and deployment environment before running commands.

## Pre-flight
- Confirm the AWS account and region.
- Confirm the intended bucket and object prefix.
- Verify the backup identity has only the required S3 permissions.
- Check available disk space and ensure the backup destination is not publicly accessible.
- Never put credentials or connection strings in shell history or committed files.

## Backup verification
Inspect the scheduled job and recent logs:
```bash
crontab -l
systemctl list-timers --all
aws s3 ls s3://<bucket>/<prefix>/ --recursive
```
Use the project's configured backup command. For a manual MongoDB dump, ensure the URI is supplied securely and the output directory is access-restricted. Verify the dump is non-empty and record its timestamp and size before upload.

## Upload and integrity
Confirm the object exists and compare expected size/checksum metadata where available:
```bash
aws s3api head-object --bucket <bucket> --key <object-key>
```
Do not treat a successful upload message alone as proof of a recoverable backup.

## Restore test
1. Select a known backup and record its object key.
2. Download it to a protected temporary directory.
3. Restore into a separate test database or isolated environment—never overwrite the live database during a test.
4. Validate collections, document counts, indexes, and representative application queries.
5. Record restore duration and any warnings.

## Example commands
```bash
aws s3 cp s3://<bucket>/<object-key> ./restore-test/
mongorestore --uri="$MONGODB_TEST_URI" --drop ./restore-test/<dump-directory>
``
The example is illustrative; adapt it to the actual archive format and project script. The test URI must point only to the isolated restore target.

## Recovery and cleanup
For a real recovery, obtain incident/change approval, identify the recovery point, preserve the current state when possible, and communicate the expected data-loss window. After testing, securely remove temporary local data and verify the test database is isolated or deleted.

## Evidence to retain
Backup timestamp, object key, size/checksum, restore start/end time, validation results, and the person approving any production recovery.
