# SysHealth Toolkit

![Bash](https://img.shields.io/badge/Language-Bash-4EAA25?logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)
![Version](https://img.shields.io/badge/Version-1.0-blue)
![Rocky Linux](https://img.shields.io/badge/Environment-Rocky%20Linux-10B981?logo=rockylinux&logoColor=white)

## Overview

SysHealth is a Bash-based system health monitoring and log analysis toolkit developed to automate routine Linux system administration tasks. It provides resource utilization diagnostics, threshold-based alerts, system log analysis, and timestamped reporting through a command-line interface.

Originally developed as a semester-long academic project at the Rochester Institute of Technology, the toolkit evolved incrementally through multiple development phases, incorporating increasingly advanced scripting, automation, and error-handling mechanisms.

## Demonstrations

### System Health Monitoring

![System Monitoring](jelielbrown/syshealth-toolkit/images/system_monitoring.png)

### Comprehensive Report Generation

![System Report Generation](jelielbrown/syshealth-toolkit/images/system_report.png)

### CLI Documentation

![System CLI Documentation](jelielbrown/syshealth-toolkit/images/system_help.png)

## Features

- CPU, memory, and disk utilization monitoring
- Configurable resource utilization thresholds
- Color-coded terminal status indicators
- System log analysis using regular expressions
- Failed authentication and login attempt detection
- Frequency analysis of recurring system errors
- Timestamped system health reports with optional file export
- Persistent application logging
- Bash strict mode and signal/error trapping
- Short-form and long-form command-line arguments
- Scheduled execution through cron

## Technical Stack

| Technology | Application |
|---|---|
| Bash | Core scripting and application logic |
| Rocky Linux 9 | Development environment |
| AWK, Grep, Sed | Text processing and data extraction |
| Cron | Task scheduling and automation |
| Git | Version control and incremental development |
| Linux utilities | System resource diagnostics |

## Installation

Clone the repository and navigate into the project directory.

```bash
git clone https://github.com/YOUR_USERNAME/syshealth-toolkit.git
cd syshealth-toolkit
chmod +x syshealth.sh
```

The toolkit is intended for Linux environments equipped with standard GNU command-line utilities.

## Usage

### System Health Monitoring

```bash
./syshealth.sh --monitor
```

Evaluates system resource utilization against predefined thresholds and displays diagnostic status indicators.

### Log Analysis

```bash
./syshealth.sh --analyze
```

Analyzes system logs for errors, warnings, recurring issues, and failed authentication attempts. Access to system logs depends on user permissions and system configuration.

### Full System Report

```bash
./syshealth.sh --report
```

Generates a comprehensive system health report containing system metadata, resource utilization metrics, health status, and log analysis.

To export the report to a file:

```bash
./syshealth.sh --report daily_report.txt
```

### Additional Commands

```bash
./syshealth.sh --help
./syshealth.sh --version
```

## Default Monitoring Thresholds

| Resource | Alert threshold |
|---|---|
| CPU utilization | 75% |
| Memory utilization | 85% |
| Disk utilization | 85% |

Threshold values can be modified directly within the script.

## Automation

Example cron configurations are provided in the `examples/` directory for scheduling health checks, log analysis, and periodic report generation.

## Application Logging

The toolkit maintains a persistent application log at:

```text
~/.syshealth.log
```

Log entries contain timestamps, severity levels, and execution details.

## Development Background

This project was developed during the Fall 2026 semester as part of NSSA-221 at the Rochester Institute of Technology.

Development emphasized modular scripting, command-line interface design, system administration, defensive programming, and the iterative implementation of software functionality through Git version control.

## Author

**Jeliel Brown**

Computing and Information Technology  
Rochester Institute of Technology
