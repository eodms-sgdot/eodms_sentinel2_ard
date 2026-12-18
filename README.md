# Sentinel-2 COG pipeline

This repository contains two AWS Lambda functions that discover Sentinel-2 Level-2A (`MSIL2A`) products and convert selected spectral bands into Cloud Optimized GeoTIFFs (COGs).

## How the Lambdas work together

1. **Watch for products.** [`s2-watch/`](s2-watch/README.md) lists objects in the Sentinel-2 product mirror for today and yesterday. It selects recently modified `MSIL2A` objects and sends each product URL to an SQS queue.
2. **Create COGs.** [`s2-create-cogs/`](s2-create-cogs/README.md) receives SQS messages, downloads and extracts each product archive, reads its metadata, converts the configured JP2 bands to COGs, and uploads the COGs and a JSON metadata file to the ARD S3 bucket.
3. **Continue downstream processing.** Other jobs can consume the COGs and metadata from the output prefix for analysis, visualization, or publication.

The watcher uses the `QUEUE_URL` environment variable. Its default source bucket is `sentinel-products-ca-mirror`; the sample test event can override the bucket and the two date prefixes. The converter currently writes to `sentinel-2-ard/s2-ard-input/Input_COG_Images/<tile>/<YYYYMMDD>/`.

## Use cases

- **Keep an ARD imagery collection current:** schedule the watcher to find newly mirrored Sentinel-2 L2A scenes and queue them for conversion.
- **Prepare imagery for web mapping:** publish COGs to a serving or analysis workflow that can read windows and overviews without downloading full scenes.
- **Support fire or land monitoring:** make the configured spectral bands and scene metadata available to downstream detection, change-analysis, or GIS workflows.
- **Test a date range or alternate source bucket:** invoke the watcher with explicit `bucket_name`, `s3_folder_today`, and `s3_folder_yesterday` values, as shown in `s2-watch/Check-yesterday-today-test.json`.

