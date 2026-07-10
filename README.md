# Linux Administration Lab

It is a production-inspired Linux administration project that demonstrates the deployment, automation, and management of a multi-server Linux infrastructure. The environment is designed to simulate a small enterprise setup using dedicated web, database, and backup servers.

## Architecture

```text
                    Users
                      │
                 HTTP / HTTPS
                      │
              +---------------+
              |   server01    |
              | Ubuntu Server |
              | Nginx         |
              | PHP-FPM       |
              +-------+-------+
                      │
                 MariaDB
                      │
              +-------+--------+
              |      db01      |
              | Debian Server  |
              | MariaDB        |
              +-------+--------+
                      │
               SSH + rsync
                      │
              +-------+--------+
              |   backup01     |
              | Rocky Linux    |
              | Backup Storage |
              +----------------+
```

## Features

* Multi-server Linux infrastructure
* Nginx web server deployment
* PHP application hosting
* MariaDB database server
* Secure SSH communication
* Automated website and database backups
* Backup centralization using `rsync`
* Bash scripting for automation
* `systemd` timer automation
* Server monitoring dashboard
* Operational documentation

## Technology Stack

| Category          | Technology                         |
| ----------------- | ---------------------------------- |
| Operating Systems | Ubuntu Server, Debian, Rocky Linux |
| Web Server        | Nginx                              |
| Application       | PHP                                |
| Database          | MariaDB                            |
| Automation        | Bash                               |
| Scheduler         | systemd Timers                     |
| Backup            | rsync                              |
| Monitoring        | Custom PHP Dashboard               |
| Version Control   | Git                                |

## Repository Structure

```text
.
├── docs/           Project documentation
├── scripts/        Automation scripts
├── configs/        Configuration examples
├── diagrams/       Architecture diagrams
├── screenshots/    Project screenshots
├── assets/         Supporting files
├── .gitignore
├── LICENSE
└── README.md
```

## Documentation

Detailed documentation is available in the `docs/` directory.

* Project Overview
* Lab Environment
* Network Configuration
* SSH Configuration
* Web Server
* Database Server
* Login Application
* Backup Server
* Monitoring
* systemd Automation
* Security
* Troubleshooting
* Disaster Recovery

## Project Status

 **Active Development**

This project is continuously improved with new features, automation, documentation, and operational enhancements.

+-----------------+
Feel Free To Explore...
