# Nagios Infrastructure Monitoring

[![Technology](https://img.shields.io/badge/Technology-Nagios-2C3E50?logo=nagios&logoColor=white)](https://www.nagios.org/)
[![Platform](https://img.shields.io/badge/Platform-Linux-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Focus](https://img.shields.io/badge/Focus-Infrastructure%20Monitoring-3C763D)](#learning-coverage)
[![Status](https://img.shields.io/badge/Status-Hands--On%20Lab-blue)](#project-status)

A hands-on infrastructure monitoring project demonstrating host availability, service health, alert configuration, and performance visibility using Nagios on Ubuntu Linux.

## Overview

This repository documents the deployment of a Nagios monitoring environment for servers and network services. It covers monitored hosts, service checks, alert notifications, troubleshooting, and the operational workflow used to identify availability or performance problems.

The project demonstrates how infrastructure monitoring turns host and service telemetry into actionable status information and incident alerts.

## Learning Coverage

| Area | Topics and skills studied |
|---|---|
| **Host monitoring** | Tracking availability and reachability for servers and network devices |
| **Service checks** | Monitoring SSH, HTTP, disk, memory, CPU, processes, and other services |
| **Nagios configuration** | Working with hosts, services, groups, checks, contacts, and templates |
| **Alerting** | Defining notification behavior for warning, critical, recovery, and unreachable states |
| **Performance monitoring** | Reviewing trends and resource-health indicators |
| **Troubleshooting** | Diagnosing failed checks, connectivity problems, and configuration errors |
| **Linux administration** | Managing Ubuntu services, networking, permissions, and diagnostics |

## Architecture

```text
Monitored Servers and Network Services
                 |
                 | Nagios Plugins and Checks
                 v
          Nagios Core
                 |
                 v
     Status Views and Alerts
                 |
                 v
        Administrators / Contacts
```

## Core Concepts

### Availability monitoring

- Use periodic checks to determine whether hosts and services are reachable.
- Distinguish host availability from individual service health.
- Monitor critical network and application endpoints.

### State and thresholds

- Interpret OK, warning, critical, unknown, and unreachable states.
- Configure thresholds that identify degraded or failed conditions.
- Apply meaningful check intervals and retry behavior.

### Alerting and response

- Route notifications to an appropriate contact or group.
- Use escalation and recovery information to support operational response.
- Investigate the underlying service or host issue rather than relying only on status color.

## Practical Workflow

1. Install and configure Nagios Core on Ubuntu Linux.
2. Define monitored hosts, host groups, and services.
3. Configure Nagios plugins and check commands.
4. Apply contacts or notification settings.
5. Validate service status and alert behavior.
6. Stop or interrupt a service to test warning and critical states.
7. Investigate the cause and confirm recovery monitoring.

## Key Operations

- Configure hosts and host groups.
- Add service checks and monitoring thresholds.
- Validate and reload Nagios configuration.
- Review service status and check output.
- Configure alert contacts and notification behavior.
- Troubleshoot unreachable or unknown checks.
- Monitor host and network recovery.

## Technologies

- Nagios Core
- Ubuntu Linux
- Nagios plugins
- Linux networking
- SSH, HTTP, and infrastructure services
- Host and service configuration

## Learning Goals

- Understand the role of infrastructure monitoring in operational environments.
- Build a clear host and service monitoring model.
- Configure checks and notification behavior for critical systems.
- Improve root-cause analysis using status and check output.
- Develop practical Linux administration and networking skills.
- Establish repeatable monitoring and recovery workflows.

## Project Status

This repository represents a hands-on infrastructure monitoring lab. It can be extended with remote agents, additional network devices, custom plugins, notification integrations, and performance graphs.

## Repository Purpose

This repository provides a professional reference for deploying and operating Nagios in a Linux environment. It documents the architecture, configuration workflow, monitoring concepts, and troubleshooting skills developed through practical use.
