# Setup

GCP includes a suite of different tools, similar to Amazon Web Services (AWS). For my research, I commonly use three: 
* BigQuery: relational database that can be queried with SQL 
* Buckets: storage buckets for any type of file 
* Vertex/Compute Engine VMs: virtual machines for running code that can be scaled up/down easily depending on computational needs. Vertex is built around JupyterLab so has an easy to access interface, but you can also use generic virtual machines. 

To setup access in your local environment, or on some other non-Google server (e.g., Grace at Yale), do the following: 
1. Install the `gcloud` command line tool ([details](https://cloud.google.com/sdk/docs/install))
2. Run `gcloud auth login` from terminal, which will open a browser page. Log into whichever Google account was given permissions 
3. Run `gcloud auth application-default login` and do the same
4. Run `gcloud config set project [project_name]` (usually `model-housing`) 

Permissions, billing, etc. are all set at the project level, so any work you do has to be with the project variable configured. I also use a `communal-data' project to store data (mostly in BigQuery) that is commonly used in many different projects, e.g., shapefiles for Census tracts. 

These steps will also work on servers like Grace and Bouchet

# Example usage

There are web UIs for [BigQuery](https://console.cloud.google.com/bigquery?project=model-housing) and [Buckets](https://console.cloud.google.com/storage/browser?project=model-housing). However, I primarily use GCP tools via Python. 

## BigQuery 
Here I cover a few of the very basics for working with BigQuery in Python. GCP has very good documentation [here](https://cloud.google.com/bigquery/docs), including guidance on how to write SQL queries. The two main benefits of using BigQuery over a local MySQL/duckdb database are 1) can scale up infinitely while still being extremely fast; 2) GCP has invested a ton into various optimizations for BigQuery, e.g. working with [geospatial data](https://cloud.google.com/bigquery/docs/geospatial-data). You can even [run regressions or estimate ML models](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create) with BigQuery, although I wouldn't recommend it. 

Initialize client as follows: 
```python
import polars as pl 
import pandas as pd 
from google.cloud import bigquery

client = bigquery.Client()
```

Pulling data from BigQuery table:
```python
# BigQuery is extremely efficient at running spatial joins.
# Here is an example that finds the tract of each LIHTC developments using its coordinates
query = f'''
select
    p.hud_id,
    tr.trct
from communal-data.LIHTC.projects p
join communal-data.geos.trct tr
    on st_covers(tr.geom, st_geogpoint(p.longitude, p.latitude)
'''
# Pull to pandas 
d = client.query(query).to_dataframe()

# Or pull to polars 
d = pl.from_arrow(client.query(query).result().to_arrow())
```

Creating a new BigQuery table, without pulling the data locally: 
```python
# Run the same query, but save to a destination
destination_table = 'communal-data.tmp.LIHTC_w_trcts' 
job_config = bigquery.QueryJobConfig(write_disposition='WRITE_TRUNCATE', # Overwrite existing table (otherwise do WRITE_APPEND)
                                     destination=destination_table)
query_job = client.query(query, job_config=job_config) 
query_job.result() # Wait for result to finish. Can let it run asynchronously by just omitting this line
```
For large tables (>50gb), it's often best to specify a [partition](https://cloud.google.com/bigquery/docs/partitioned-tables) column in the job config. 

Creating a new BigQuery table from a pandas DataFrame:
```python
d = pd.DataFrame([[1,2,3], [4,5,6]], columns=['a', 'b', 'c'])
job_config = bigquery.LoadJobConfig(write_disposition='WRITE_TRUNCATE')
job = client.load_table_from_dataframe(d, destination_table, job_config=job_config) 
job.result()
```
For polars DataFrames you can just add `d.to_pandas()` first, or see [here](https://docs.pola.rs/user-guide/io/bigquery/#write) for going direct Polars-->BQ. 

Deleting a table:
```python
client.delete_table(destination_table, not_found_ok=True)
```

### BQ pricing

BigQuery charges $6 per terabyte scanned. While this rarely become prohibitively expensive, for querying large table (e.g., Infutor migration histories) please put some thought into how you write the query. 

Here are a few rules of thumb: 
- Only query the columns that you need. Be expectially careful using `*` anywhere, as it will query all the columns. For example, if you want to count rows within a group, use `count(1)` instead of `count(*)`
- Many tables are partitioned, which means data is saved in chunks according to whatever column you partition on. For example, the Corelogic data is partitioned on `fips_code` (which are county-level identifiers). Including `where fips_code=17031` as a condition will query data for Cook County, IL, and the cost of scanning that much smaller slice of the table will be much lower. 
- Some tables _require_ that you filter on the partition. This is just to make you think twice before querying without any partition-filters. If you need to scan the whole table, you can just include conditions that are true for the entire dataset, such as `where fips_code>0` 
- If you frequently need to use the same data that is a derivative of one (or many) large tables, save off the result first either locally or in another BigQuery table. In general, the "build data" and "analyze data" steps should be separate, especially when the "build data" step is slow/costly. 


## GCP buckets
Buckets are basically a super-sized version of Google Drive -- you can store anything you'd like there, and it has similar file system structure. I generally use it to store raw versions of data (e.g., before creating a cleaned BigQuery table to hold the data), or to store files that I want to be able to easily access from many different environments. 

Pandas and polars can directly read/write directly using an objects URL: 
```python
# Read in (note that you can read from the communal-data project even if your config is set to model-housing project)
d_pandas = pd.read_csv('gs://communal-data/opportunity_atlas/tract_outcomes_early.csv')
d_polars = pl.read_csv('gs://communal-data/opportunity_atlas/tract_outcomes_early.csv')

# Write back as a parquet
d_pandas.to_parquet('gs://communal-data/opportunity_atlas/tract_outcomes_early.parquet')
d_polars.write_parquet('gs://communal-data/opportunity_atlas/tract_outcomes_early.parquet')
```

For other types of Python objects, a good option is usually to write as a pickle file, which takes a bit more work:
```python
import pickle 
import gcsfs
fs = gcsfs.GCSFileSystem(project = 'model-housing', token='cloud')

# Write
dict = {'hello':'world'}
with fs.open('gs://communal-data/test_dict.pickle', 'wb') as handle:
    pickle.dump(dict, handle)

# Read
with fs.open('gs://communal-data/test_dict.pickle', 'rb') as handle:
    dict = pickle.load(handle)
```
