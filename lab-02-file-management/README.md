# Lab 02 — File Management

**Ubuntu 24.04 LTS · WSL2 · Bash**

I simulated a failed configuration change and investigated why a rollback appeared to succeed even though the restored file was empty. I rebuilt the expected configuration and verified three backup copies. This exercise used local files and did not run a live application.

## Incident and diagnosis

I accidentally redirected the application settings into `database.conf`. I then copied an empty `app.conf` into both backups. After simulating a deployment of version 2.0 on port 9090, I saved that configuration as `app.conf.failed` and restored the daily copy.

The first `diff -s` reported identical files. Checking the byte counts with `stat` revealed that both were empty.

| File | First audit | Final audit |
| --- | ---: | ---: |
| `config/app.conf` | 0 bytes | 45 bytes |
| `config/database.conf` | 76 bytes | 31 bytes |
| `backups/daily/app.conf.bak` | 0 bytes | 45 bytes |
| `backups/weekly/config/app.conf` | 0 bytes | 45 bytes |
| `backups/weekly/config/database.conf` | 76 bytes | 31 bytes |
| `logs/application.log` | 0 bytes | 32 bytes |

## Recovery

I reconstructed version 1.0 from the lab requirements, separated the database settings and refreshed the daily and weekly backups. I retained the failed version for comparison.

### Application settings

```ini
ENVIRONMENT=production
VERSION=1.0
PORT=8080
```

### Database settings

```ini
DB_HOST=localhost
DB_PORT=5432
```

## Verification

I ran these checks from the simulated application directory.

```bash
cd ~/linux-labs/lab02/cloud-company
cat config/app.conf
cat config/database.conf
stat -c '%n | %s bytes | %U | %G | %a' config/*
diff -s config/app.conf backups/daily/app.conf.bak
diff -s config/app.conf backups/weekly/config/app.conf
diff -s config/database.conf backups/weekly/config/database.conf
cat logs/application.log
ls -1 temp/
tree -aph .
```

All three comparisons reported identical contents. The configuration files had mode `644` and owner and group `ricieri`. The weekly directory also contained a copy of `app.conf.failed` because I copied the whole configuration directory.

I corrected a missing append operator in the logging command and confirmed that the log contained `Rollback completed successfully`. The final audit showed ten temporary files, from `temp11.tmp` through `temp20.tmp`.

## Lessons for future deployments

- Check the expected version, port and required keys before copying a configuration. Two empty files can pass a comparison.
- Use `>` to replace file contents and `>>` to append a log entry.
- Preview generated names with `echo temp{01..20}.tmp` before batch operations.
- Test a backup by restoring it to a separate directory and checking its contents against the requirements. The final audit here verified file contents only.