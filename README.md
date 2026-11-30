SELECT
    object_name,
    run_id,
    started_at,
    finished_at,
    unix_timestamp(finished_at)
      - unix_timestamp(started_at) AS duration_seconds,
    status
FROM db_dev_df6_travail.audit_run
ORDER BY started_at DESC
LIMIT 30;
