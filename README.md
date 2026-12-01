# TechVault – Apache Camel starter documentation

This starter pack adds an Apache Camel learning section to an existing MkDocs project.

## Add it to your project

1. Back up your existing `mkdocs.yml`.
2. Extract the `docs/apache-camel/` folder into your existing project's `docs/` folder.
3. Open `mkdocs.yml.example` and merge its `nav` entries into your existing `mkdocs.yml`.
4. If you do not already have the Material theme installed:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   pip install mkdocs-material
   ```

5. Run the documentation site:

   ```powershell
   mkdocs serve
   ```

6. Open http://127.0.0.1:8000.

Do not replace your existing `mkdocs.yml` blindly: merge the navigation entries and keep your existing `site_name`, theme, plugins, and other settings.

## Apache Camel examples

The starter guide uses the official Camel CLI/JBang quick-start flow and includes both YAML DSL and Java DSL examples. The examples are educational starting points; check the component documentation for production configuration.

## Source references

- https://camel.apache.org/docs/
- https://camel.apache.org/manual/camel-jbang-getting-started.html
- https://camel.apache.org/manual/architecture.html
- https://camel.apache.org/manual/dsl.html
