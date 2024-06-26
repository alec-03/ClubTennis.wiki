This is just a list of all daemons/cronjobs that run. Might be good to try and space them out as much as possible:
### Cronjobs
- Every minute: run the autodeploy.sh script (pretty lightweight)
- Every wednesday at midnight: delete all .log files

### Daemon threads
- Backup email daemon: every 48 hours at 23:00
- Match warning daemon: every 6 hours at 4:00, 10:00, 16:00...
- Match expiry daemon: every day at 2:00 (AM)
- Match deletion daemon: every 48 hours at 0:00

