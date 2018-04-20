# Monitor for new/more secure versions

## Python packages

Use the [Beacon Security Analysis](https://github.com/clcert/beacon-security-analysis) tool, and look for `safety` reports. If a package is insecure, upgrade to the next bugfix version on the requirements.txt file and then upgrade the service.

## Docker images 

Using the same Beacon Security Analysis tool, and search for `image` reports. You will find all available tags for all images included. Prioritize changes in patch versions. See [Semantic Versioning](https://semver.org/) for more information.

# Test changes locally first

That really goes without saying ;)

# Establish maintenance windows

Find addequate moments for upgrade, especially in critical services, like the generator, collector and nginx, then upgrade those services as detailed in the following section.

# Upgrade Docker services

When upgrading a service while still running, do the following:
1. Find your service name listing all of them using `docker-compose config --services`
2. Upgrade the service using `docker-compose up -d --no-deps --build <service_name>`

### Updating priority list inside main server
1. `frontend`
2. `api`
3. `generator`
4. `postgres`
5. `redis`
6. `monitor`

Is highly recommendable to update each of the modules separately (not together in the same command) to ensure a good synchronization between them.