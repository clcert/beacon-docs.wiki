# Monitor for new/more secure versions

## Python packages

Use the [Beacon Security Analysis](https://github.com/clcert/beacon-security-analysis) tool, and search for `safety` reports. If a package is insecure, upgrade to the next bugfix version on the requirements.txt file and then upgrade the service.

## Docker images 

# Test changes locally first

# Establish maintenance windows

Find addequate moments for upgrade, especially in critical services, like the generator, collector and nginx, then upgrade those services as detailed in the following section.

# Upgrade Docker services

When upgrading a service while still running, do the following:
1. Find your service name listing all of them using `docker-compose config --services`
2. Upgrade the service using `docker-compose up -d --no-deps --build <service_name>`