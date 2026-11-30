# MIGRATION FROM SALTSTACK TO ANSIBLE

This repository contains synthetic SaltStack examples designed for testing migration tooling. The migration involves converting three distinct Salt state configurations of varying complexity levels to Ansible. The repository demonstrates core Salt features including state management, pillar data (configuration variables), Jinja2 templating, service orchestration, and state dependencies.

**Migration Scope**: 3 independent Salt state configurations
**Estimated Complexity**: Low to Medium (synthetic test examples with well-defined scope)
**Estimated Timeline**: 2-3 days for conversion + 1-2 days for testing and validation
**Risk Level**: Low (self-contained examples without production dependencies)

## Module Migration Plan

This repository contains SaltStack state files that need individual migration planning:

### MODULE INVENTORY

**trivial-nginx**:
- Description: Basic nginx package installation demonstrating the simplest possible Salt state using pkg.installed
- Path: trivial/salt
- Technology: SaltStack
- Key Features: Single package installation with no configuration or service management

**medium-webserver**:
- Description: Nginx web server deployment with configuration management, service control, and pillar-driven templating
- Path: medium/salt
- Technology: SaltStack  
- Key Features: Package installation, Jinja2 templated nginx.conf with configurable worker processes (4), worker connections (1024), server name (example.com), port (80), service enablement and restart on configuration change using watch requisite

**complex-application-stack**:
- Description: Full Python Django application stack with PostgreSQL 14 database backend, user/group management, Python virtual environment, systemd service, and multi-state orchestration
- Path: complex/salt
- Technology: SaltStack
- Key Features: User creation (appuser UID 5000, appgroup GID 5000), PostgreSQL 14 installation with pg_hba.conf authentication configuration, Python 3 virtual environment with Django 4.2.0 dependencies, systemd service unit with auto-restart, file recursion for static assets, state dependency chain (users → postgresql → application), OS-conditional repository management using grains (Debian package repository)

### Infrastructure Files

- **trivial/README.md**: Documentation for basic nginx installation example, describes pkg.installed usage
- **medium/README.md**: Documentation for webserver configuration example, describes state requisites and templating
- **medium/pillar/webserver.sls**: Pillar data containing nginx configuration parameters (worker_processes, worker_connections, server_name, port, root_path)
- **medium/templates/nginx.conf.jinja**: Jinja2 template for nginx configuration file with pillar variable substitution
- **complex/README.md**: Documentation for full application stack, describes advanced Salt features and state orchestration
- **complex/salt/top.sls**: Salt top file defining state application order across all minions (users, postgresql, application)
- **complex/pillar/app.sls**: Comprehensive pillar data with application configuration including database credentials, secret keys, allowed hosts, logging configuration, and PostgreSQL tuning parameters
- **complex/templates/app_config.py.jinja**: Django settings template with database connection, debug settings, logging configuration, and grains-based system information
- **complex/templates/pg_hba.conf.jinja**: PostgreSQL client authentication configuration with pillar-driven network access rules
- **complex/templates/myapp.service.jinja**: Systemd unit file template for Django application service with PostgreSQL dependency
- **complex/files/app/requirements.txt**: Python dependencies (Django 4.2.0, psycopg2-binary 2.9.6, gunicorn 20.1.0, python-dotenv 1.0.0)
- **complex/files/app/static/index.html**: Static web assets for recursive file deployment

### Target Details

- **Operating System**: Debian-based Linux (Ubuntu or Debian). The complex example includes Debian-specific conditional logic for PostgreSQL APT repository configuration using `grains['os_family'] == 'Debian'` and `grains['oscodename']`. The medium and trivial examples use generic package managers compatible with Debian/Ubuntu systems. Default to Ubuntu 22.04 LTS for testing.
- **Virtual Machine Technology**: Not specified in the source configurations
- **Cloud Platform**: Not specified - these are infrastructure-agnostic examples designed for local testing with salt-call

## Migration Approach

### Key Dependencies to Address

**Salt-Specific Dependencies:**
- **salt://files/** file source: Replace with Ansible `copy` or `file` modules using relative paths or role file structure
- **salt://templates/** template source: Replace with Ansible `template` module using `.j2` extensions and role template structure
- **virtualenv.managed state**: Replace with `ansible.builtin.pip` module using `virtualenv` parameter or community.general.python_virtualenv
- **pkgrepo.managed state**: Replace with `ansible.builtin.apt_repository` module for Debian systems
- **Pillar data structure**: Migrate to Ansible variables in `group_vars/`, `host_vars/`, or role defaults/vars

**Python Package Dependencies (complex example):**
- **Django (4.2.0)**: Application framework - will be installed via pip in Ansible using requirements.txt
- **psycopg2-binary (2.9.6)**: PostgreSQL Python adapter - will be installed via pip
- **gunicorn (20.1.0)**: WSGI HTTP server - will be installed via pip
- **python-dotenv (1.0.0)**: Environment variable management - will be installed via pip

**System Package Dependencies:**
- **postgresql-14**: Replace with ansible.builtin.package or ansible.builtin.apt using postgresql-14 package
- **postgresql-contrib-14**: Replace with ansible.builtin.package for PostgreSQL extensions
- **python3-psycopg2**: System package for PostgreSQL Python bindings
- **nginx**: Web server package installation
- **python3, python3-pip, python3-venv**: Python runtime and tools

### Security Considerations

**Secrets and Credentials Management:**
- **Database password in pillar**: The complex example contains `password: changeme_in_production` in `complex/pillar/app.sls`. This must be migrated to Ansible Vault encrypted variables. Occurrences: 1 database credential in complex module
- **Django secret key in pillar**: The value `secret_key: change_this_secret_key` in pillar data must be encrypted using ansible-vault and stored in group_vars or host_vars. Occurrences: 1 application secret key in complex module
- **Hardcoded credentials in templates**: Database password is referenced in `app_config.py.jinja` template via pillar variable - ensure the Ansible variable is vault-encrypted before template rendering
- **PostgreSQL pg_hba.conf authentication**: Authentication rules are templated from pillar data - ensure network access restrictions are maintained during migration
- **File permissions**: Sensitive configuration files use mode 640 (app_config.py) and 750 (config directory) - preserve these restrictive permissions in Ansible file/template tasks

**Service Security:**
- **PostgreSQL data directory permissions**: mode 700 for /var/lib/postgresql/14/main must be maintained
- **Systemd service user isolation**: Application runs as non-root appuser (UID 5000) - preserve user/group in Ansible systemd service
- **Network exposure**: PostgreSQL configured for localhost-only access in pillar - maintain this restriction

**Template Security:**
- **Jinja2 to Jinja2 migration**: Both Salt and Ansible use Jinja2, but variable syntax differs (pillar['key'] → vars['key'] or direct variable reference). Review all 4 templates for proper escaping and variable substitution
- **SQL injection prevention**: Application uses Django ORM which provides protection - no direct SQL in templates

### Technical Challenges

**State Requisites and Dependencies:**
- Challenge: Salt uses `require`, `watch`, `require_in` for state ordering. The complex example has a dependency chain: users → postgresql → application, with watch directives triggering service restarts on configuration changes.
- Mitigation: Convert `require` to Ansible task ordering using `when` conditions or role dependencies. Convert `watch` to handlers that are notified by file/template tasks. Use meta dependencies or role dependencies in meta/main.yml for inter-role ordering.

**Grains vs. Ansible Facts:**
- Challenge: Complex example uses `grains['os_family']`, `grains['oscodename']`, `grains['fqdn']`, `grains['host']`, and `grains['os']` for conditional logic and template rendering.
- Mitigation: Map to Ansible facts: `grains['os_family']` → `ansible_os_family`, `grains['oscodename']` → `ansible_distribution_release`, `grains['fqdn']` → `ansible_fqdn`, `grains['host']` → `ansible_hostname`, `grains['os']` → `ansible_distribution`.

**Virtualenv Management:**
- Challenge: Salt's `virtualenv.managed` state creates and manages Python virtual environments. The complex example creates a venv at `/home/appuser/app/venv` with specific Python version and user ownership.
- Mitigation: Use `ansible.builtin.pip` module with `virtualenv` and `virtualenv_python` parameters, or use `ansible.builtin.command` to run `python3 -m venv` with appropriate user and creates conditions to ensure idempotency.

**File Recursion:**
- Challenge: Salt's `file.recurse` state copies entire directory trees. The complex example recursively deploys static files from `salt://files/app/static` with specific ownership and permissions.
- Mitigation: Use Ansible's `ansible.builtin.copy` module with `src` pointing to a directory (trailing slash) or `ansible.posix.synchronize` module for more complex scenarios. Ensure recursive directory mode and file mode are properly set.

**Package Repository Management:**
- Challenge: The complex example conditionally adds PostgreSQL APT repository only on Debian-based systems using `pkgrepo.managed` with key URL.
- Mitigation: Use `ansible.builtin.apt_repository` with `when: ansible_os_family == "Debian"` condition. Use `ansible.builtin.apt_key` or include key in repository definition.

**Top File and State Inclusion:**
- Challenge: Salt's `top.sls` defines which states apply to which minions. The complex example uses `include` directive to compose states.
- Mitigation: Convert to Ansible playbook with role inclusion or import_tasks/include_role. The top file's minion targeting ('*') becomes Ansible inventory host patterns.

### Migration Order

The migration should proceed in complexity order to validate conversion patterns incrementally:

1. **trivial-nginx** (Priority 1: Low risk, foundational validation)
   - Single state file with one pkg.installed declaration
   - Validates basic package installation conversion
   - No dependencies, templates, or services - ideal for testing core conversion logic
   - Estimated effort: 1-2 hours

2. **medium-webserver** (Priority 2: Moderate complexity, introduces core features)
   - Introduces pillar data, templates, service management, and requisites
   - Validates variable substitution, file management, and service handlers
   - Depends on successful trivial conversion patterns
   - Estimated effort: 4-6 hours

3. **complex-application-stack** (Priority 3: High complexity, full feature validation)
   - Multi-state orchestration with users, postgresql, and application states
   - Tests state dependencies, grains/facts, includes, virtualenv, and file recursion
   - Validates complete role structure with dependencies
   - Requires all patterns from trivial and medium examples
   - Estimated effort: 8-12 hours

**Inter-module Dependencies**: The complex example has explicit state dependencies (application requires users and postgresql) that must be preserved through Ansible role dependencies or play ordering.

### Assumptions

**Repository Purpose and Usage:**
- These are synthetic examples designed for migration tool testing, not production configurations
- The examples are self-contained and do not reference external state files or pillar sources outside the repository
- Each example (trivial, medium, complex) is intended to be independent and can be tested in isolation

**Pillar Data and External Configuration:**
- All required pillar data is contained within the repository's pillar/ directories
- No external pillar sources (pillar_roots, ext_pillar) are assumed to exist
- The complex example's database password and secret key are placeholder values intended to be replaced in production

**Target Environment:**
- Target systems are assumed to be Debian/Ubuntu-based Linux distributions based on the conditional repository logic
- Systems have internet access for package installation from standard repositories and PostgreSQL APT repository
- Python 3 is available on target systems (required for Ansible and application runtime)

**Salt Execution Model:**
- The examples were designed to run with `salt-call --local` for standalone testing
- No Salt master/minion infrastructure is assumed
- Grains data comes from the local system where salt-call executes

**Package Availability:**
- PostgreSQL 14 packages are available from the PostgreSQL APT repository
- Nginx packages are available from default distribution repositories
- Python packages (Django 4.2.0, psycopg2-binary 2.9.6, etc.) are available from PyPI

**File Paths and Locations:**
- Application installation path `/home/appuser/app` is assumed to be valid and accessible
- PostgreSQL data directory `/var/lib/postgresql/14/main` follows Debian/Ubuntu conventions
- System configuration paths (/etc/nginx, /etc/postgresql, /etc/systemd/system) are standard locations

**Service Management:**
- Target systems use systemd for service management (evidenced by the systemd unit template)
- Services (nginx, postgresql, myapp) can be enabled and started via systemd
- Service restart on configuration change is expected behavior

**State Execution and Idempotency:**
- All Salt states are designed to be idempotent and can be run multiple times
- File modes, ownership, and content are enforced on each state run
- Service states use 'running' and 'enable: True' to ensure desired state

**Template and File References:**
- All template sources (salt://templates/*.jinja) are relative to the salt file_root
- All file sources (salt://files/*) are relative to the salt file_root
- No external file sources (http://, https://, ftp://) are used

**Network and Connectivity:**
- PostgreSQL is configured for localhost-only access with specific allowed_networks from pillar
- The Django application listens on 0.0.0.0:8000 (all interfaces) as defined in the systemd service
- Nginx in medium example listens on port 80

**Version Specificity:**
- PostgreSQL version 14 is explicitly specified and must be maintained in migration
- Django 4.2.0 specific version requirement suggests compatibility constraints
- Python 3 (not Python 2) is required for the application

**Ambiguities Requiring Clarification:**

- **Database initialization**: The complex example installs PostgreSQL but does not explicitly create the database (`myapp_db`) or user (`myapp_user`) - unclear if this is handled by application migration scripts or expected to be added to the Salt states
- **Static file source completeness**: Only `index.html` is visible in the file tree under `complex/files/app/static/` - unclear if additional static files exist that weren't shown
- **Application entrypoint**: The systemd service references `manage.py` but no Django project structure is visible in the repository - unclear if this is expected to exist or be created separately
- **Nginx in complex example**: The complex README mentions "reverse proxy" but only the medium example contains nginx states - unclear if nginx should be added to the complex example
- **Secret rotation**: No guidance on how often or by what mechanism the placeholder secrets should be rotated
- **Testing methodology**: While the README describes how to test with salt-call, no test cases or expected outcomes are defined
- **Production deployment**: Examples are marked as synthetic/testing - unclear what additional hardening would be needed for production use
