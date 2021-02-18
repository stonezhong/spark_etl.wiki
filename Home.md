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
        <td>key</td>
        <td>type</td>
        <td>example</td>
        <td>description</td>
    </tr>
    <tr>
        <td>deployment_location</td>
        <td>string</td>
        <td>hdfs:///etl/type</td>
        <td>description</td>
    </tr>
</table>

## spark_etl.vendors.local.pyspark_job_submitter
## spark_etl.vendors.oracle.dataflow_job_submitter

# Job Deployer
## spark_etl.deployers.hdfs_deployer
## spark_etl.deployers.s3_deployer
## spark_etl.vendors.oracle.dataflow_job_deployer
## spark_etl.vendors.local.job_deployer


