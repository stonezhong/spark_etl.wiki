# Welcome to the spark_etl wiki!

* [Job Submitter](#Job-Submitter)
    * [spark_etl.job_submitters.livy_job_submitter.LivyJobSubmitter](#spark_etljob_submitterslivy_job_submitterlivyjobsubmitter)
    * [spark_etl.vendors.local.pyspark_job_submitter](#spark_etlvendorslocalpyspark_job_submitter)
    * [spark_etl.vendors.oracle.dataflow_job_submitter](#spark_etlvendorsoracledataflow_job_submitter)
* [Job Deployer](#Job-Deployer)
    * [spark_etl.deployers.hdfs_deployer](#)
    * [spark_etl.deployers.s3_deployer](#)
    * [spark_etl.vendors.oracle.dataflow_job_deployer](#)
    * [spark_etl.vendors.local.job_deployer](#)

# Job Submitter
## spark_etl.job_submitters.livy_job_submitter.LivyJobSubmitter
This job submitter submit job via [Livy REST APIs](https://livy.incubator.apache.org/docs/latest/rest-api.html).
To config this job submitter, you need the following configs:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>service_url</td>
        <td>string</td>
        <td><code>http://10.0.0.18:60008/</code></td>
        <td>The endpoint for the livy service</td>
    </tr>
    <tr>
        <td>username</td>
        <td>string</td>
        <td><code>root</code></td>
        <td>The livy username, if missing, it will access livy API without username and password</td>
    </tr>
    <tr>
        <td>password</td>
        <td>string</td>
        <td><code>changeme</code></td>
        <td>The livy user's password</td>
    </tr>
    <tr>
        <td>bridge</td>
        <td>string</td>
        <td>spnode1</td>
        <td>bridge host machine name. You can omit it for now. In the future, we will use this host to run yarn log and download the log file to client</td>
    </tr>
    <tr>
        <td>stage_dir</td>
        <td>string</td>
        <td>/root/.stage</td>
        <td>A local directory path on the bridge host, you can omit it for now since we haven't implemented the download yarn log yet</td>
    </tr>
    <tr>
        <td>run_dir</td>
        <td>string</td>
        <td>hdfs:///beta/etl/runs</td>
        <td>The base directory for the run, the run directory for the job is actually a subdir with run-id, in the above case, it would be hdfs:///beta/etl/runs/{run-id}</td>
    </tr>
</table>

## spark_etl.vendors.local.pyspark_job_submitter
## spark_etl.vendors.oracle.dataflow_job_submitter

# Job Deployer
## spark_etl.deployers.hdfs_deployer
## spark_etl.deployers.s3_deployer
## spark_etl.vendors.oracle.dataflow_job_deployer
## spark_etl.vendors.local.job_deployer


