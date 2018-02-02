The following is a list of security tools reccommended for automatic analysis of security vulnerabilities
in the application:

# Static code analyzers

* [Bandit](https://github.com/openstack/bandit): This analyzes Python (Flask) code for security vulnerabilities.
* [Gixy](https://github.com/yandex/gixy): This analyzes NginX's configuration for security vulnetabilities.

# Dependency analyzers

* [Safety](https://pyup.io/safety/): Analyzes pip environments for insecure packages.

# Web Security Scanners

* [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project): ZAP allows for web
vulnerability scans. It travels through the site's map and scans it for vulnerabilities.

# Anti-(D)DoS testers

* <https://github.com/shekyan/slowhttptest>
* <https://github.com/processone/tsung>
* Siege: <https://www.joedog.org/>

# (D)DoS protection

* [Mitigating DDoS Attacks with NGINX and NGINX Plus](https://www.nginx.com/blog/mitigating-ddos-attacks-with-nginx-and-nginx-plus/)

# Database

* [10 Ways To Bolster PostgreSQL Security](https://www.upguard.com/articles/10-ways-to-bolster-postgresql-security): This guide contains information on how to harden PostgreSQL's configuration.
* [How To Secure Your Redis Installation on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-secure-your-redis-installation-on-ubuntu-14-04): Same as above, but for Redis.