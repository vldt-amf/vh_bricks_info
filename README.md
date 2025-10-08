# Codebase Structure
This section gives an overview of how the reposistory is structured and includes some tips on how best to structure your code.
## Package Manager
The package manager used in this repo is `uv` (https://docs.astral.sh/uv/). Running the `setup_env.sh` script will install this and get the environment setup for you. 

`uv` manages the virtual environment (similar to conda environment on `vh_core`). When running python scripts you should use the following command to invoke the virtual environment.
```bash
uv run python ./scripts/my_script.py
```

Similarly, when running tests you should use the command 
```bash
uv run pytest ./tests/path/to/my_test.py
```

## Modules
The repo is broken out into three modules, `core`, `projects` and `tasks`. The `core` module is for generalized functionality that is not project specific. The `projects` module is for project specific logic (e.g. `curif`, `mbsf`, `pirelli`), related templates and cofig. The `tasks` module is for concrete implementations of the logic in `projects`.

### `core`
The core module is for generalized functionality that can form the building blocks of pipelines. Things that would usually be part of a stored procedure in `vh_core` can go in this module. The `sql` submodule contains `create_table_as`, `run_sql_combos`, `create_or_merge_delta_table` and similar functionality. It also has modules for config, logging and utilities.


### `projects`
In general, modules here serve as a home for building blocks that make up a data pipeline. It is a good pattern to put any "plumbing" for your pipeline here for separation of concerns, and then orchestrate your pipeline with a task in the `tasks` folder.

For example, the `curif` submodule has templates for RIF queries, a config file for filters, and an execution file for rendering and executing the templates, and rolling up and saving the results. 


### `tasks`
The tasks module is for concrete implementations of the logic in the core folder. To again use CURIF as an example, we use the same generalized templates to run CURIF by year and CURIF by month. It's a good idea to limit the scope of your task to producing a single delta table (i.e. table written to disk). This helps keep pipelines idempotent and enables easy rerun on failure.

 Each task should provide an entry point through a main function. For example:

```python
def main():
    """Entry point for Databricks job execution."""
    # Parse arguments to configure the task
    args = parse_arguments()

    my_func(**args)

# Run the main function when called.
if __name__ == "__main__":
    main()
```

Your main function can allow arguments to be passed, such as a year list, month list, environment. We can configure the parameters that are passed through the databricks workflow UI on CCW.

# Testing
You can write tests and run them locally against a local spark instance with the command 
```bash
uv run pytest ./tests/path/to/my_test.py
```

We can test a lot locally using python and spark. It's very useful for catching small errors like a bad join or something that would raise a `RuntimeError` before deploying to CCW. Having AI agents build tests for your code is a great use in my opinion.

There are three types of tests: `unit`, `integration` and `e2e`. Each test can be marked by adding a line `@pytest.mark.unit` (or `integration` or `e2e`) as a decorator to your test. `unit` tests are meant to use mocks and do not invoke local spark. `integration` tests are meant to run against a local spark cluster with test data (see the `tests` folder for examples). `e2e` tests are meant to run against our databricks environment with CLIF data (not yet implemented).

# Deployment on CCW Databricks

This guide walks you through the process of packaging, uploading, and deploying the code to the CCW production environment.

### 1. Package the Code

Run the following script from the root directory to create the dist/bricks_verdi.zip file:

```bash
./scripts/package.sh
```

### 2. Submit an upload request through the CCW File Transfer Request System
Sign in to https://www2.ccwdata.org/web/guest and navigate to https://www2.ccwdata.org/web/guest/my-ccw/application-links.

Select Secure File Transfer System (SFTS). Click through Uploads -> VDI and drag the /dist/bricks_verdi.zip file here.

Select File Transfer Request System (FTRS) -> File Uploads -> Create New Request

From the location dropdown select Virtual Desktop and select your bricks_verdi.zip file

### 3. Transfer file on Prod
Sign in to CCW Prod.

Move the bricks_verdi.zip file from the Uploads folder to the U:\DUA_056452\_Transfers\toDatabricks folder.

**Note** : It might take a few minutes to show up in the \toDatabricks folder.

### 4. Deploy
Run the code_deployment notebook at /Workspace/dua_056452/1_Code_Deployment/code_deployment.py

The module should now be installed properly and importable as bricks_verdi

**Note**: Anytime you want to import the module you will need to add it to the sys path:
 ```python
 sys.path.insert(0, "/dbfs/FileStore/libs/bricks_verdi")
 ```