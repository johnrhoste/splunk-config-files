# splunk-config-files

** IMPORTANT **

These files are NOT INTENDED FOR ENTERPRISE, COMMERCIAL, OR PRODUCTION ENVIRONMENTS.

** IMPORTANT **

This repo is a collection of preferred Splunk configurations for a standard environment.

The OUTPUTS file tells Splunk where to send the data. It enables load balancing across multiple indexers and ensures data is encrypted in transit.

The INPUTS file monitors local log files and monitors a standard network port. It assigns the correct index, sourcetype, and host metadata before sending it out.

PROPS handles parsing rules. This configuration handles Line Breaking (crucial for performance) and Timestamp Extraction so Splunk doesn't have to guess where a log starts and ends.

TRANSFORM is used in tandem with props.conf to mask sensitive data (like PII or credit card numbers) or to route specific data to a different index or nullQueue (discarding noise).

INDEXES defines how data is stored, aged, and deleted. This config sets up an index with a 30-day retention policy and prevents the disk from filling up.

