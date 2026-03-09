# Small Business Automation Toolkit

A collection of lightweight Python tools designed to automate repetitive operational tasks commonly encountered in small businesses.

## Purpose

Many small organizations spend time manually triaging emails, monitoring systems, or reviewing logs.  
These scripts demonstrate how simple automation tools can reduce manual workload and improve operational visibility.

## Tools Included

### 1. Ticket Categorizer
Reads incoming messages from a CSV file and automatically categorizes them into:
- Sales leads
- Support requests
- General inquiries

### 2. System Health Monitor
Checks system metrics such as:
- CPU usage
- Disk utilization
- System uptime

Outputs a simple health report.

### 3. Log Analyzer
Scans application logs to identify:
- error frequency
- repeated failures
- warning patterns

## Technologies Used

- Python
- CSV data processing
- Basic system monitoring

## Example Use Case

A small service company receives dozens of client emails daily.  
Instead of manually sorting them, the ticket categorizer script automatically organizes incoming messages into actionable categories.

## Future Improvements

- API integration with email providers
- Slack alerting
- Web dashboard for monitoring results