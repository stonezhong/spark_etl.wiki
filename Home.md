# Welcome to the spark_etl wiki!

* [Job Submitters](#job-submitters)
* [Job Submitter Classes](#job-submitter-classes)
    * [spark_etl.job_submitters.LivyJobSubmitter](#spark_etljob_submitterslivyjobsubmitter)
    * [spark_etl.vendors.local.PySparkJobSubmitter](#spark_etlvendorslocalpysparkjobsubmitter)
    * [spark_etl.vendors.oracle.DataflowJobSubmitter](#spark_etlvendorsoracledataflowjobsubmitter)
* [Job Deployer Classes](#job-deployer-classes)
    * [spark_etl.deployers.hdfs_deployer.HDFSDeployer](#spark_etldeployershdfs_deployerhdfsdeployer)
    * [spark_etl.deployers.s3_deployer.S3Deployer](#spark_etldeployerss3_deployers3deployer)
    * [spark_etl.vendors.oracle.DataflowDeployer](#spark_etlvendorsoracledataflowdeployer)
    * [spark_etl.vendors.local.LocalDeployer](#spark_etlvendorslocallocaldeployer)
* [Demos](#demos)
    * [Prepare](#prepare)
    * [Build Application](#build-application)
    * [Deploy and run application with PySpark](#deploy-and-run-application-with-pyspark)
    * [Deploy and run application with on premise Spark Cluster](#deploy-and-run-application-with-on-premise-spark-cluster)
    * [Deploy and run application with Oracle OCI DataFlow without instance principals](#deploy-and-run-application-with-oracle-oci-dataflow-without-instance-principals)
    * [Deploy and run application with Oracle OCI DataFlow with instance principals](#deploy-and-run-application-with-oracle-oci-dataflow-with-instance-principals)
    * [Deploy and run application with AWS EMR](#deploy-and-run-application-with-aws-emr)

# Job Submitters
A job submitter is responsible to submit a job via the `run` method. If the job failed or if it failed to submit the job, it raises `SparkETLLaunchFailure` exception.

You can run a job via the function below form a job submitter:
```python
job_submitter.run(
    deployment_location,    # this is the location where the job is deployed to
    options={},             # vendor specific option for jobs, different job submitter support different options
    args={},                # the arguments you want to pass to the job
    handlers=[],            # a list of handlers, each handler may handler ask from server while we are pulling job status
    on_job_submitted=None,  # a callback, invoked once the job is successfully submitted
    cli_mode=False          # launch the job in CLI (interactive mode).
)
```

# Job Submitter Classes
## spark_etl.job_submitters.LivyJobSubmitter
It submit job via [Livy REST APIs](https://livy.incubator.apache.org/docs/latest/rest-api.html).

Configurations:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>livy.host</td>
        <td>string</td>
        <td><code>spnode1</code></td>
        <td>The FQDN or IP for the host that runs the livy service, default value is <code>127.0.0.1</code></td>
    </tr>
    <tr>
        <td>livy.port</td>
        <td>string</td>
        <td><code>8998</code></td>
        <td>The TCP port livy service listens, default value is <code>8998</code></td>
    </tr>
    <tr>
        <td>livy.protocol</td>
        <td>string</td>
        <td><code>http</code></td>
        <td>The protocol for livy service, either <code>http</code> or <code>https</code>, default value is <code>http</code></td>
    </tr>
    <tr>
        <td>livy.username</td>
        <td>string</td>
        <td><code>jsmith</code></td>
        <td>The livy username, you can omit it if you want to access livy anonymously.</td>
    </tr>
    <tr>
        <td>livy.password</td>
        <td>string</td>
        <td><code>abc</code></td>
        <td>The livy password, only useful if livy.username is present.</td>
    </tr>
    <tr>
        <td>livy.via_tunnel</td>
        <td>string</td>
        <td><code>true</code></td>
        <td>Shall we access livy using ssh tunnel? If yes, we are using the bridge as ssh tunnel.</td>
    </tr>
    <tr>
        <td>bridge</td>
        <td>string</td>
        <td><code>spnode1</code></td>
        <td>bridge host machine name. This host MUST have hdfs command installed and can access HDFS via hdfs command</td>
    </tr>
    <tr>
        <td>stage_dir</td>
        <td>string</td>
        <td><code>/root/.stage</code></td>
        <td>Any file need to upload to HDFS will be staged here and then upload to HDFS, and file download from HDFS will be saved to here, and then scp to client</td>
    </tr>
    <tr>
        <td>run_dir</td>
        <td>string</td>
        <td><code>hdfs:///beta/etl/runs</code></td>
        <td>The base directory for the run, the run directory for the job is actually a subdir with run-id, in the above case, it would be hdfs:///beta/etl/runs/{run-id}</td>
    </tr>
    <tr>
        <td>ssh_config.config</td>
        <td>string</td>
          <td>
              <a href="https://github.com/stonezhong/spark_etl/wiki/Sample-ssh_config-for-LivyJobSubmitter">Here is an example</a>
          </td>
        <td>Customer provided ssh config, see also <code>man ssh_config</code></td>
    </tr>
    <tr>
        <td>ssh_config.keys</td>
        <td>dict</td>
        <td>
            <a href="https://github.com/stonezhong/spark_etl/wiki/Sample-ssh_config-for-LivyJobSubmitter">Here is an example</a>
        </td>
        <td>ssh keys referenced by the <code>ssh_config.config</code></td>
    </tr>
</table>

## spark_etl.vendors.local.PySparkJobSubmitter
It submits job to local pyspark. Assuming you have JRE and pyspark package installed.

Configurations:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>run_dir</td>
        <td>string</td>
        <td><code>"/home/stonezhong/etl_lab/runs"</code></td>
        <td>the base directory for all runs</td>
    </tr>
    <tr>
        <td>enable_aws_s3</td>
        <td>bool</td>
        <td><code>True</code></td>
        <td>Do you want this pyspark job to access AWS S3 buckets?</td>
    </tr>
    <tr>
        <td>aws_account</td>
        <td>string</td>
        <td>
            <code>"~/.aws/account.json"</code>
            here is an example for the file:
            <pre>
{
    "aws_access_key_id": "AKIAJOSKAN6NVMHKITJA",
    "aws_secret_access_key": "3xTut4v7XriEJvOFXaHrU26Usmf5Xfrjk90PvfKu"
}</pre>
        </td>
        <td>If missing, we will access AWS S3 anonymously</td>
    </tr>
    <tr>
        <td>aws_s3_buffer_dir</td>
        <td>string</td>
        <td><code>"/home/stonezhong/spark-etl-lab/src/local-lake/s3-buffer"</code></td>
        <td>A directory AWS S3 buffer</td>
    </tr>
</table>

## spark_etl.vendors.oracle.DataflowJobSubmitter
It submits job to Oracle OCI DataFlow Service.

Configurations:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>region</td>
        <td>string</td>
        <td><code>IAD</code></td>
        <td>The OCI region you application is deployed</td>
    </tr>
    <tr>
        <td>run_base_dir</td>
        <td>string</td>
        <td><code>oci://dataflow-runs@idrnu3akjpv5/prod_hwd</code></td>
        <td>The base location for the run directory</td>
    </tr>
</table>

# Job Deployer Classes
## spark_etl.deployers.hdfs_deployer.HDFSDeployer
It deploys spark-etl application to HDFS.

Configurations:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>bridge</td>
        <td>string</td>
        <td><code>spnode1</code></td>
        <td>bridge host machine name. This host MUST have hdfs command installed and can access HDFS via hdfs command</td>
    </tr>
    <tr>
        <td>stage_dir</td>
        <td>string</td>
        <td><code>/root/.stage</code></td>
        <td>Any file need to upload to HDFS will be staged here and then upload to HDFS, and file download from HDFS will be saved to here, and then scp to client</td>
    </tr>
    <tr>
        <td>ssh_config.config</td>
        <td>string</td>
        <td>same as <code>LivyJobSubmitter</code></td>
        <td></td>
    </tr>
    <tr>
        <td>ssh_config.keys</td>
        <td>string</td>
        <td>same as <code>LivyJobSubmitter</code></td>
        <td></td>
    </tr>
</table>

## spark_etl.deployers.s3_deployer.S3Deployer
It deploys spark-etl application to AWS S3 bucket.

Configurations:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>aws_account</td>
        <td>string</td>
        <td><code>~/.aws/account.json</code></td>
        <td>Optional, Your AWS account file. If you have this, you do not need aws_access_key_id and aws_secret_access_key</td>
    </tr>
    <tr>
        <td>aws_access_key_id</td>
        <td>string</td>
        <td><code>XXX</code></td>
        <td>Optional, Your AWS access key id</td>
    </tr>
    <tr>
        <td>aws_secret_access_key</td>
        <td>string</td>
        <td><code>XXX</code></td>
        <td>Optional, Your AWS secret access key</td>
    </tr>
</table>

## spark_etl.vendors.oracle.DataflowDeployer
It deploys spark-etl application to Oracle OCI DataFlow Service.

Configurations:
<table>
    <tr>
        <th>key</th>
        <th>type</th>
        <th>example</th>
        <th>description</th>
    </tr>
    <tr>
        <td>region</td>
        <td>string</td>
        <td><code>IAD</code></td>
        <td>The OCI region where the application lives</td>
    </tr>
    <tr>
        <td>dataflow.compartment_id</td>
        <td>string</td>
        <td><code>ocid1.tenancy.oc1..aaaa...</code></td>
        <td>The id of the compartment where this application belongs to</td>
    </tr>
    <tr>
        <td>dataflow.driver_shape</td>
        <td>string</td>
        <td><code>VM.Standard2.1</code></td>
        <td>The VM shape for the driver</td>
    </tr>
    <tr>
        <td>dataflow.executor_shape</td>
        <td>string</td>
        <td><code>VM.Standard2.1</code></td>
        <td>The VM shape for all executors</td>
    </tr>
    <tr>
        <td>dataflow.num_executors</td>
        <td>integer</td>
        <td><code>1</code></td>
        <td>The number of executors, at least need to be 1</td>
    </tr>
</table>


## spark_etl.vendors.local.LocalDeployer
It deploys spark-etl application to local file system, mainly work with PySparkJobSubmitter together.

There is no configuration needed.

# Demos
We are going to run a sample spark application, source code at [here](https://github.com/stonezhong/spark_etl/tree/master/examples/myapp), the demo app is very simple, it just creates a dataframe and print it out. The idea is to show how to build, deploy and run this application in various different apache spark platforms.

## Prepare
```bash
git clone https://github.com/stonezhong/spark_etl.git
cd spark_etl/examples
mkdir .venv
python3 -m venv .venv
source .venv/bin/activate
pip install pip setuptools --upgrade
pip install spark-etl
```

## Build Application
Let build the sample application
```bash
./etl.py -a build --app-dir ./myapp --build-dir ./myapp/build
```

## Deploy and run application with PySpark
PySpark is a python package, it allows you to run spark job locally, without the need to setup a cluster.

File: config_local.json
```
{
    "deployer": {
        "class": "spark_etl.vendors.local.LocalDeployer",
        "args": [
            {
            }
        ]
    },
    "job_submitter": {
        "class": "spark_etl.vendors.local.PySparkJobSubmitter",
        "args": [
            {
                "run_dir": "/home/stonezhong/etl_lab/runs"
            }
        ]
    },
    "job_run_options": {
    }
}
```

You need to install pyspark package
```bash
# You also need to make sure you have Java 8
pip install pyspark
```

To deploy the application:
```
./etl.py -a deploy -c config_local.json --build-dir ./myapp/build --deploy-dir /home/stonezhong/etl_lab/apps/myapp
```

To run the application
```
./etl.py -a run -c config_local.json --deploy-dir /home/stonezhong/etl_lab/apps/myapp    --version 1.0.0.1
```

## Deploy and run application with on premise Spark Cluster
File: config_hdfs.json
```
{
    "deployer": {
        "class": "spark_etl.deployers.HDFSDeployer",
        "args": [
            {
                "bridge": "spnode1",
                "stage_dir": "/root/.stage"
            }
        ]
    },
    "job_submitter": {
        "class": "spark_etl.job_submitters.LivyJobSubmitter",
        "args": [
            {
                "service_url": "http://10.0.0.18:60008/",
                "bridge": "spnode1",
                "stage_dir": "/root/.stage",
                "run_dir": "hdfs:///etl/runs"
            }
        ]
    },
    "job_run_options": {
        "conf": {
            "spark.yarn.appMasterEnv.PYSPARK_PYTHON": "python3",
            "spark.executorEnv.PYSPARK_PYTHON": "python3"
        }
    }
}
```

To deploy the application:
```
./etl.py -a deploy -c config_hdfs.json --build-dir ./myapp/build --deploy-dir hdfs:///etl/apps/myapp
```

To run the application
```
./etl.py -a run -c config_hdfs.json --deploy-dir hdfs:///etl/apps/myapp    --version 1.0.0.1
```

## Deploy and run application with Oracle OCI DataFlow without instance principals
First, you need to install oci-core to your virtual environment you just created
```
pip install oci oci-core
```

Second, you need to update common_requirements.txt, add oci-core as dependency.
**A rebuild of app is sometimes needed when shifting to different platform, as your app may has extra dependency in different platforms**

File: config_oci_noip.json
```
{
    "deployer": {
        "class": "spark_etl.vendors.oracle.DataflowDeployer",
        "args": [
            {
                "region": "IAD",
                "oci_config": {
                    "log_requests": false,
                    "additional_user_agent": false,
                    "pass_phrase": null,
                    "key_file": "/home/stonezhong/.oci/oci_api_key.pem",
                    "region": "IAD",
                    "tenancy": "ocid1.tenancy.oc1..aaaaaaaax7td4zfyexbwdz3tvcgsolgtw5okcvmnzpjryfzfgpvoamk74t3a",
                    "user": "ocid1.user.oc1..aaaaaaaa7w622vhkumwop4dasnbx2pfoluzlzojmjwuhim733hhd2vtaiqxq",
                    "fingerprint": "2b:3d:75:f3:00:10:60:32:94:9b:82:56:82:e2:c1:a4"
                },
                "dataflow": {
                    "compartment_id": "ocid1.tenancy.oc1..aaaaaaaax7td4zfyexbwdz3tvcgsolgtw5okcvmnzpjryfzfgpvoamk74t3a",
                    "driver_shape": "VM.Standard2.1",
                    "executor_shape": "VM.Standard2.1",
                    "num_executors": 1
                }
            }
        ]
    },
    "job_submitter": {
        "class": "spark_etl.vendors.oracle.DataflowJobSubmitter",
        "args": [
            {
                "oci_config": {
                    "log_requests": false,
                    "additional_user_agent": false,
                    "pass_phrase": null,
                    "key_file": "/home/stonezhong/.oci/oci_api_key.pem",
                    "region": "IAD",
                    "tenancy": "ocid1.tenancy.oc1..aaaaaaaax7td4zfyexbwdz3tvcgsolgtw5okcvmnzpjryfzfgpvoamk74t3a",
                    "user": "ocid1.user.oc1..aaaaaaaa7w622vhkumwop4dasnbx2pfoluzlzojmjwuhim733hhd2vtaiqxq",
                    "fingerprint": "2b:3d:75:f3:00:10:60:32:94:9b:82:56:82:e2:c1:a4"
                },
                "region": "IAD",
                "run_base_dir": "oci://dataflow-runs@idrnu3akjpv5/test"
            }
        ]
    },
    "job_run_options": {
        "display_name": "test"
    }
}
```

To deploy the application:
```
./etl.py -a deploy \
    -c config_oci_noip.json \
    --build-dir ./myapp/build \
    --deploy-dir oci://dataflow-apps@idrnu3akjpv5/testapps/myapp
```

To run the application
```
./etl.py -a run \
    -c config_oci_noip.json \
    --deploy-dir oci://dataflow-apps@idrnu3akjpv5/testapps/myapp \
    --version 1.0.0.1
```

## Deploy and run application with Oracle OCI DataFlow with instance principals
First, you need to install oci-core to your virtual environment you just created
```
pip install oci oci-core
```

Second, you need to update common_requirements.txt, add oci-core as dependency.
**A rebuild of app is sometimes needed when shifting to different platform, as your app may has extra dependency in different platforms**

File: config_oci_ip.json
```
{
    "deployer": {
        "class": "spark_etl.vendors.oracle.DataflowDeployer",
        "args": [
            {
                "region": "IAD",
                "dataflow": {
                    "compartment_id": "ocid1.tenancy.oc1..aaaaaaaax7td4zfyexbwdz3tvcgsolgtw5okcvmnzpjryfzfgpvoamk74t3a",
                    "driver_shape": "VM.Standard2.1",
                    "executor_shape": "VM.Standard2.1",
                    "num_executors": 1
                }
            }
        ]
    },
    "job_submitter": {
        "class": "spark_etl.vendors.oracle.DataflowJobSubmitter",
        "args": [
            {
                "region": "IAD",
                "run_base_dir": "oci://dataflow-runs@idrnu3akjpv5/test"
            }
        ]
    },
    "job_run_options": {
        "display_name": "test"
    }
}
```

To deploy the application:
```
./etl.py -a deploy \
    -c config_oci_ip.json \
    --build-dir ./myapp/build \
    --deploy-dir oci://dataflow-apps@idrnu3akjpv5/testapps/myapp
```

To run the application
```
./etl.py -a run \
    -c config_oci_ip.json \
    --deploy-dir oci://dataflow-apps@idrnu3akjpv5/testapps/myapp \
    --version 1.0.0.1
```

## Deploy and run application with AWS EMR
First, you need to install oci-core to your virtual environment you just created
```
pip install boto3
```

Second, you need to update common_requirements.txt, add `boto3==1.17.11` as dependency. And **rebuild of app is needed**

```bash
./etl.py -a build --app-dir ./myapp --build-dir ./myapp/build
```

File: config_emr.json (sensitive information has been masked)
```
{
    "deployer": {
        "class": "spark_etl.deployers.S3Deployer",
        "args": [
            {
                "aws_access_key_id": "XXX",
                "aws_secret_access_key": "XXX"
            }
        ]
    },
    "job_submitter": {
        "class": "spark_etl.job_submitters.livy_job_submitter.LivyJobSubmitter",
        "args": [
            {
                "service_url": "http://localhost:8998/",
                "bridge": "emrmain",
                "stage_dir": "/home/hadoop/.stage",
                "run_dir": "s3://stonezhong-emr-runs"
            }
        ]
    },
    "job_run_options": {
        "conf": {
            "spark.yarn.appMasterEnv.PYSPARK_PYTHON": "python3",
            "spark.executorEnv.PYSPARK_PYTHON": "python3"
        }
    }
}
```

To deploy the application:
```
./etl.py -a deploy \
    -c config_emr.json \
    --build-dir ./myapp/build \
    --deploy-dir s3://stonezhong-emr-apps/myapp
```

Now, let's start a AWS EMR cluster. Here is the config:
* Release is emr-6.2.0, choose Hadoop 3.2.1, Spark 3.0.1, and Livy 0.7.0
* After last step completes: Clusters enters waiting state
* master : 1 instance, m4.large
* Core: 2 instances, m4.large
* Logging: Use s3://stonezhong-emr-logging/
* EC2 key pair: for-emr

Create an entry in your ssh config file
* ip is the master's IP, you can find that in the EMR-AWS console
* for-emr.pem is the certificate you set when you create the cluster.

```
Host emrmain
    HostName 34.239.102.41
    User hadoop
    IdentityFile /mnt/DATA_DISK/ssh/keys/aws/for-emr.pem
```

Now create a ssh tunnel for livy:
```
ssh -L 8998:localhost:8998 emrmain
```

Now run the application
```bash
./etl.py -a run \
    -c config_emr.json \
    --deploy-dir s3://stonezhong-emr-apps/myapp \
    --version 1.0.0.1
```
You can access http://localhost:8998/ to see the output from your job.
