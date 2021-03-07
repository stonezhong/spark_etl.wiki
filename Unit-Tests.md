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

# run all unit tests
bin/run_tests.sh

# run a given unit test
source ~/test/.venv/bin/activate
python -m pytest -s ${PROJECT_ROOT}/test/spark_etl/deployers/test_s3_deployer.py
```
Since the unit test result is checked in, so you can see it at [https://stonezhong.github.io/spark_etl/htmlcov/index.html](https://stonezhong.github.io/spark_etl/htmlcov/index.html)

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
