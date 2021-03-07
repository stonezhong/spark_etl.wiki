* [Prepare](#prepare)
* [Run unit tests](#run-unit-tests)
* [View Test Result](#view-test-result)
* [Generate API documents](#generate-api-documents)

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

# View Test Result
You can open file `$PROJECT_ROOT/docs/htmlcov/index.html` in browser and see the result.
```bash
# In Ubuntu
x-www-browser $PROJECT_ROOT/docs/htmlcov/index.html
```

# Generate API documents
```bash
bin/generate_docs.sh
```
