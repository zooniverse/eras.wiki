# Troubleshooting Tips

*  If you are receiving Postgres errors where Timescale Functions are not recognized; double check that the Timescale Extension is installed.  If not, run the following: 
```
CREATE EXTENSION IF NOT EXISTS timescaledb CASCADE; 
```

* If you are receiving errors in specs where Continuous Aggregates Views are not recognized, ensure that continuous aggregate is within rake task of `db setup::development`. Rake task defined here: 
https://github.com/zooniverse/eras/blob/main/lib/tasks/db.rake#L18-L78