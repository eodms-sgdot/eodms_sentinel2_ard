# Sentinel-2 product watcher

This Lambda looks for recently modified Sentinel-2 Level-2A (`MSIL2A`) product archives in an S3 source bucket and submits their URLs to an SQS queue. The create-COGs Lambda consumes those messages; see the [pipeline overview](../README.md).

By default, it checks today's and yesterday's `Sentinel-2/S2MSI2A/YYYY/MM/DD/` prefixes in `sentinel-products-ca-mirror`. The `QUEUE_URL` environment variable is required. An invocation event may override the bucket with `bucket_name` and the prefixes with `s3_folder_today` and `s3_folder_yesterday`; an example is provided in `Check-yesterday-today-test.json`.

The current code selects objects modified within the preceding 20 minutes. It requests up to 1,000 objects per prefix and does not paginate results. The Lambda needs permission to list the source bucket and send messages to the configured queue.
