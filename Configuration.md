| Name                           | Desc.                                     | Type                  | Default                                                           |
| ------------------------------ | ----------------------------------------- | --------------------- | ----------------------------------------------------------------- |
| OSV_BUCKET_BASE_URL            | OSV bucket base URL                       | str                   | https://osv-vulnerabilities.storage.googleapis.com                |
| OSV_ECOSYSTEMS                 | OSV ecosystems                            | CommaSeparatedStrings | https://osv-vulnerabilities.storage.googleapis.com/ecosystems.txt |
| OSV_BUCKET_TIMEOUT             | Max time to wait for downloading file     | int                   | 180                                                               |
| ENABLE_OSSF_MALICIOUS_PACKAGES | Whether to ingest OSSF malicious packages | bool                  | True                                                              |
| ARQ_CRON_JOBS_RUN_AT_START_UP  | Whether to run the cron job at start up   | bool                  | True                                                              |
| ARQ_CRON_JOBS_HOUR             | hour(s) to run the cronjob on, 0 - 23     | CommaSeparatedStrings | 0                                                                 |
| ARQ_CRON_JOBS_MINUTE           | minute(s) to run the job on, 0 - 59       | CommaSeparatedStrings | 0                                                                 |
