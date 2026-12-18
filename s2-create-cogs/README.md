# Sentinel-2 COG creator

This Lambda consumes SQS messages containing Sentinel-2 product URLs, downloads and extracts each SAFE archive, reads scene metadata, converts configured JP2 bands to Cloud Optimized GeoTIFFs, and uploads the COGs and a JSON metadata file to S3. The watcher that sends these messages is described in the [pipeline overview](../README.md).

The current band list is configured in `lambda_function.py`. The conversion module writes outputs to `sentinel-2-ard/s2-ard-input/Input_COG_Images/<tile>/<YYYYMMDD>/`, including band COGs and `metadata_<product>.json`. Processing uses temporary local storage under `/tmp`.

The Lambda execution role needs permission to read the source product URLs and write to the output bucket. Temporary extraction and staging files are cleaned up after each product is processed.
