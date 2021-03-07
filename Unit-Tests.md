# Prepare

You need to setup environment variable `PROJECT_ROOT`, it should point to the root directory of the library code. Here is an example:
```bash
export PROJECT_ROOT=~/DATA_DISK/projects/spark_etl
```

Then you should setup python virtual environment for the test environment. You just need to do it once:
```bash
bin/setup-test-env.sh
```

# Run unit tests
```bash
bin/run_tests.sh
```

# Generate API documents
```bash
bin/generate_docs.sh
```
