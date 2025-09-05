 Linux Logging Practice

This repository documents my journey into understanding Linux log files, logging daemons, and kernel messages. It contains notes and scripts that demonstrate how logs are stored, viewed, and rotated in Linux systems.

The purpose is to practice, remember, and demonstrate my progress as I learn Linux system administration concepts.


📂 Repository Contents

File/Folder Description

explore_logs.sh Lists common log files in /var/log and previews their contents.
view_logs.sh Shows how to read logs using cat, tail, and journalctl.
rotated_logs.sh Demonstrates how log rotation works by checking rotated/archived logs.
notes/ Markdown notes about Linux logging concepts (daemons, log files, methods).


📘 Topics Covered

1. Log Files

/var/log/boot.log – boot messages

/var/log/auth.log (Debian/Ubuntu) or /var/log/secure (RHEL/CentOS) – authentication & security events

/var/log/cron – scheduled tasks

/var/log/syslog (Debian/Ubuntu) or /var/log/messages (RHEL/CentOS) – general system messages

/var/log/dmesg – kernel ring buffer

2. Logging Daemons

syslogd – traditional system logger

klogd – kernel message logger

rsyslogd – modern syslog daemon (extends syslogd)

journald – systemd’s logging service

3. Methods of Viewing Logs

cat, less, head, tail -f

dmesg for kernel logs

journalctl for systemd logs

4. Log Rotation

logrotate manages old logs

Rotated files have extensions like .1, .gz

✨ Future Improvements

Add a script to filter logs by keyword (e.g., authentication failures).

Add examples of configuring rsyslog.

Add hands-on with journalctl advanced filters.
