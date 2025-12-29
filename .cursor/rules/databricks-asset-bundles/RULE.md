# Databricks Asset Bundles Best Practices

## Core Principles

Databricks Asset Bundles (DABs) streamline development, testing, and deployment of data and AI projects. Follow these best practices to create maintainable, scalable bundles.

## Bundle Structure

### Project Organization

```
bundle/
├── databricks.yml              # Main configuration file
├── resources/
│   ├── jobs/
│   │   ├── etl_job.yml
│   │   └── ml_training.yml
│   ├── pipelines/
│   │   └── data_pipeline.yml
│   └── clusters/
│       └── compute.yml
├── src/
│   ├── notebooks/
│   │   └── process_data.py
│   └── wheels/
│       └── my_package/
├── tests/
│   └── test_notebooks/
├── .gitignore
└── README.md
```

### databricks.yml Structure

```yaml
# databricks.yml
bundle:
  name: my-data-project

include:
  - resources/jobs/*.yml
  - resources/pipelines/*.yml

variables:
  workspace_url: ${var.workspace_url}
  cluster_size: ${var.cluster_size}
  python_version: "3.10"

targets:
  dev:
    mode: development
    default: true
    workspace:
      host: ${var.workspace_url}
    variables:
      environment: dev
      cluster_size: "Standard_D3_v2"
  
  staging:
    mode: production
    workspace:
      host: ${var.staging_workspace_url}
    variables:
      environment: staging
      cluster_size: "Standard_D4_v2"
  
  prod:
    mode: production
    workspace:
      host: ${var.prod_workspace_url}
    variables:
      environment: prod
      cluster_size: "Standard_D4_v2"
```

## Configuration Best Practices

### Modularize Configuration

**Split complex configurations into multiple files:**

```yaml
# databricks.yml
bundle:
  name: my-project

include:
  - resources/jobs/*.yml
  - resources/clusters/*.yml
  - resources/pipelines/*.yml

# resources/jobs/etl_job.yml
resources:
  jobs:
    etl_job:
      name: "ETL Job - ${bundle.environment}"
      tasks:
        - task_key: extract
          notebook_task:
            notebook_path: src/notebooks/extract_data
          existing_cluster_id: ${resources.clusters.main_cluster.cluster_id}
```

### Use Variables

**Define variables for environment-specific settings:**

```yaml
# databricks.yml
variables:
  workspace_url: ${var.workspace_url}
  python_version: "3.10"
  spark_version: "13.3.x-scala2.12"
  node_type_id: "i3.xlarge"
  min_workers: 1
  max_workers: 3

targets:
  dev:
    variables:
      environment: dev
      min_workers: 1
      max_workers: 2
  
  prod:
    variables:
      environment: prod
      min_workers: 2
      max_workers: 10
```

### Environment-Specific Configurations

```yaml
targets:
  dev:
    mode: development
    default: true
    workspace:
      host: https://dev-workspace.cloud.databricks.com
    variables:
      environment: dev
      cluster_size: "Standard_D3_v2"
      data_path: "/mnt/dev/data"
  
  prod:
    mode: production
    workspace:
      host: https://prod-workspace.cloud.databricks.com
    variables:
      environment: prod
      cluster_size: "Standard_D4_v2"
      data_path: "/mnt/prod/data"
```

## Resource Definitions

### Jobs

**Define jobs with clear structure:**

```yaml
# resources/jobs/etl_job.yml
resources:
  jobs:
    etl_job:
      name: "ETL Pipeline - ${bundle.environment}"
      
      # Job-level settings
      timeout_seconds: 3600
      max_concurrent_runs: 1
      schedule:
        quartz_cron_expression: "0 0 * * * ?"  # Daily at midnight
        timezone_id: "America/New_York"
      
      # Email notifications
      email_notifications:
        on_success: ["team@example.com"]
        on_failure: ["alerts@example.com"]
      
      # Tasks
      tasks:
        - task_key: extract
          description: "Extract data from source"
          notebook_task:
            notebook_path: src/notebooks/extract_data
            base_parameters:
              source_path: ${var.data_path}/raw
              output_path: ${var.data_path}/staging
          existing_cluster_id: ${resources.clusters.main_cluster.cluster_id}
          timeout_seconds: 1800
        
        - task_key: transform
          description: "Transform data"
          depends_on:
            - task_key: extract
          notebook_task:
            notebook_path: src/notebooks/transform_data
            base_parameters:
              input_path: ${var.data_path}/staging
              output_path: ${var.data_path}/processed
          existing_cluster_id: ${resources.clusters.main_cluster.cluster_id}
          timeout_seconds: 1800
        
        - task_key: load
          description: "Load data to destination"
          depends_on:
            - task_key: transform
          notebook_task:
            notebook_path: src/notebooks/load_data
            base_parameters:
              input_path: ${var.data_path}/processed
              output_path: ${var.data_path}/final
          existing_cluster_id: ${resources.clusters.main_cluster.cluster_id}
          timeout_seconds: 1800
```

### Clusters

**Define reusable cluster configurations:**

```yaml
# resources/clusters/main_cluster.yml
resources:
  clusters:
    main_cluster:
      name: "Main Cluster - ${bundle.environment}"
      spark_version: ${var.spark_version}
      node_type_id: ${var.node_type_id}
      num_workers: ${var.min_workers}
      autoscale:
        min_workers: ${var.min_workers}
        max_workers: ${var.max_workers}
      spark_conf:
        spark.databricks.cluster.profile: "singleNode"
        spark.master: "local[*]"
      custom_tags:
        Environment: ${bundle.environment}
        ManagedBy: "Databricks Asset Bundles"
      libraries:
        - pypi:
            package: "pandas==2.0.0"
        - pypi:
            package: "numpy==1.24.0"
```

### Pipelines

**Define Delta Live Tables pipelines:**

```yaml
# resources/pipelines/data_pipeline.yml
resources:
  pipelines:
    data_pipeline:
      name: "Data Pipeline - ${bundle.environment}"
      storage: ${var.data_path}/pipelines
      configuration:
        key1: value1
        key2: value2
      clusters:
        - label: default
          num_workers: ${var.min_workers}
          autoscale:
            min_workers: ${var.min_workers}
            max_workers: ${var.max_workers}
      libraries:
        - notebook:
            path: src/notebooks/pipeline_notebook
      target: ${var.target_schema}
      development: ${bundle.mode == "development"}
      continuous: false
      photon: true
```

## Template Helpers

### Using Template Helpers

**Leverage built-in template helpers:**

```yaml
# Use bundle UUID for unique identifiers
resources:
  jobs:
    my_job:
      name: "Job-{{bundle_uuid}}"
      tags:
        BundleUUID: "{{bundle_uuid}}"

# Use workspace host
variables:
  workspace_host: "{{workspace_host}}"

# Use path separator for cross-platform compatibility
paths:
  notebook_path: "src{{path_separator}}notebooks{{path_separator}}process_data"

# Use random int for testing
test_id: "{{random_int 1000 9999}}"

# Use UUID for unique identifiers
resource_id: "{{uuid}}"
```

### Custom Templates

**Create reusable templates:**

```yaml
# templates/job_template.yml
resources:
  jobs:
    {{.job_name}}:
      name: "{{.job_name}} - ${bundle.environment}"
      tasks:
        - task_key: main
          notebook_task:
            notebook_path: {{.notebook_path}}
          existing_cluster_id: ${resources.clusters.main_cluster.cluster_id}
```

## Deployment

### Deployment Commands

**Use appropriate deployment commands:**

```bash
# Validate bundle
databricks bundle validate

# Deploy to default target (dev)
databricks bundle deploy

# Deploy to specific target
databricks bundle deploy -t staging
databricks bundle deploy -t prod

# Deploy with variables
databricks bundle deploy -t prod \
  --var workspace_url=https://prod-workspace.cloud.databricks.com

# Run deployed job
databricks bundle run etl_job

# Run with parameters
databricks bundle run etl_job \
  --params source_path=/mnt/data/raw \
  --params output_path=/mnt/data/processed
```

### Deployment Best Practices

1. **Always validate before deploying:**
   ```bash
   databricks bundle validate
   ```

2. **Use dry-run to preview changes:**
   ```bash
   databricks bundle deploy --dry-run
   ```

3. **Deploy to dev first, then promote:**
   ```bash
   databricks bundle deploy -t dev
   # Test and validate
   databricks bundle deploy -t staging
   # Test and validate
   databricks bundle deploy -t prod
   ```

4. **Use version control for all changes:**
   - Commit bundle configurations to Git
   - Use pull requests for reviews
   - Tag releases

## CI/CD Integration

### GitHub Actions

**Automate deployment with GitHub Actions:**

```yaml
# .github/workflows/databricks-bundle.yml
name: Deploy Databricks Bundle

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Databricks CLI
        uses: databricks/setup-cli@v1
      
      - name: Validate Bundle
        run: databricks bundle validate
        env:
          DATABRICKS_HOST: ${{ secrets.DATABRICKS_HOST }}
          DATABRICKS_TOKEN: ${{ secrets.DATABRICKS_TOKEN }}
  
  deploy-dev:
    needs: validate
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Databricks CLI
        uses: databricks/setup-cli@v1
      
      - name: Deploy to Dev
        run: databricks bundle deploy -t dev
        env:
          DATABRICKS_HOST: ${{ secrets.DATABRICKS_DEV_HOST }}
          DATABRICKS_TOKEN: ${{ secrets.DATABRICKS_DEV_TOKEN }}
  
  deploy-prod:
    needs: validate
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Databricks CLI
        uses: databricks/setup-cli@v1
      
      - name: Deploy to Production
        run: databricks bundle deploy -t prod
        env:
          DATABRICKS_HOST: ${{ secrets.DATABRICKS_PROD_HOST }}
          DATABRICKS_TOKEN: ${{ secrets.DATABRICKS_PROD_TOKEN }}
```

## Python Wheels

### Building and Deploying Wheels

**Package Python code as wheels:**

```yaml
# databricks.yml
artifacts:
  my_package:
    type: whl
    path: src/wheels/my_package

resources:
  jobs:
    my_job:
      tasks:
        - task_key: main
          python_wheel_task:
            package_name: my_package
            entry_point: main
            parameters:
              - "--input-path"
              - "/mnt/data/input"
          libraries:
            - whl: ${artifacts.my_package}
```

**Build wheel:**

```bash
# Build wheel
databricks bundle build

# Deploy with wheel
databricks bundle deploy
```

## Workspace Collaboration

### Bundle Resources in Workspace

**Deploy and manage bundles in workspace:**

```bash
# Deploy bundle to workspace
databricks bundle deploy

# List deployed resources
databricks bundle resources list

# Generate configuration from existing resource
databricks bundle generate job my_existing_job

# Bind bundle to workspace resource
databricks bundle deployment bind job my_job
```

### Collaboration Best Practices

1. **Use Git for version control**
2. **Review changes in pull requests**
3. **Use workspace deployment for collaboration**
4. **Keep bundle and workspace in sync**
5. **Document bundle structure and usage**

## Configuration Generation

### Generate from Existing Resources

**Generate bundle configuration from workspace resources:**

```bash
# Generate job configuration
databricks bundle generate job my_existing_job

# Generate pipeline configuration
databricks bundle generate pipeline my_existing_pipeline

# Generate cluster configuration
databricks bundle generate cluster my_existing_cluster
```

### Binding Resources

**Bind bundle to workspace resources:**

```bash
# Bind job
databricks bundle deployment bind job my_job

# Bind pipeline
databricks bundle deployment bind pipeline my_pipeline

# Verify binding
databricks bundle resources list
```

## Best Practices Summary

### Do's ✅
- Modularize configuration with multiple YAML files
- Use variables for environment-specific settings
- Define clear target environments (dev, staging, prod)
- Validate bundle before deploying
- Use version control for all configurations
- Integrate with CI/CD pipelines
- Document bundle structure and usage
- Use template helpers for dynamic values
- Test in dev before promoting to prod
- Keep bundle and workspace in sync

### Don'ts ❌
- Don't hardcode environment-specific values
- Don't skip validation before deployment
- Don't deploy directly to production
- Don't commit secrets or tokens
- Don't ignore bundle structure organization
- Don't mix development and production configurations
- Don't skip documentation
- Don't ignore workspace collaboration features
- Don't use inconsistent naming conventions
- Don't ignore error handling in jobs

## Migration from dbx

### Migration Steps

1. **Export existing dbx configuration:**
   ```bash
   dbx deploy --dry-run
   ```

2. **Generate bundle from workspace:**
   ```bash
   databricks bundle generate
   ```

3. **Migrate configuration:**
   - Convert dbx YAML to bundle format
   - Update paths and references
   - Test in dev environment

4. **Validate and deploy:**
   ```bash
   databricks bundle validate
   databricks bundle deploy -t dev
   ```

## Security

### Secrets Management

**Never commit secrets:**

```yaml
# Use environment variables
variables:
  api_key: ${var.api_key}  # Set via environment or CI/CD secrets

# Use Databricks secrets
resources:
  jobs:
    my_job:
      tasks:
        - task_key: main
          notebook_task:
            notebook_path: src/notebooks/process_data
          spark_python_task:
            python_file: src/scripts/process.py
          environment:
            DATABRICKS_SECRET_SCOPE: "my-secret-scope"
```

### Access Control

- Use service principals for CI/CD
- Follow principle of least privilege
- Use workspace-level permissions
- Review access regularly

## Final Thoughts

> "Databricks Asset Bundles enable infrastructure as code for data and AI projects."

Remember:
- **Modularize** for maintainability
- **Version control** all configurations
- **Validate** before deploying
- **Test** in dev before production
- **Automate** with CI/CD
- **Document** your bundles
- **Collaborate** using workspace features

Build bundles that are maintainable, scalable, and reliable.
