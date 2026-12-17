### Prepare package
1. Install uv package
- `https://docs.astral.sh/uv/getting-started/installation/`
2. Copy pyproject.toml file.
3. Run command `uv sycn`
4. Test dbt is working by run `dbt --version`

### Setup dbt
1. Inital dbt project without profile setup
- `dbt init --skip-profile-setup {project_name}`
2. Copy profile.yml and pass to the same directory with dbt_project.yml
3. Test everything work properly
- `dbt debug`