TASK-5: PROCESS MANAGEMENT

AIM
To study and implement Linux process management and system monitoring commands including process creation, listing, filtering, termination, memory and CPU monitoring, and service management.

TOOLS AND COMMANDS USED
sleep
ps
grep
kill
top
vmstat
free
uptime
systemctl
REPOSITORY CONTENTS
This repository contains ordered screenshots demonstrating Linux process management and system monitoring commands.

STEPS PERFORMED
PROCESS CREATION
Command: sleep 300
This command creates a process that sleeps for 300 seconds.
PROCESS LISTING AND HIERARCHY
Command: ps -eo pid,ppid,stat,cmd
This command displays running processes with their PID, PPID, and state.

PROCESS FILTERING
Command: ps aux | grep sleep
This command filters and displays processes related to the sleep command.

PROCESS TERMINATION
Command: kill 
This command terminates the sleep 300 process using its process ID.
VERIFICATION OF TERMINATION
Command: ps aux | grep sleep
This command confirms that the process has been successfully terminated.

SYSTEM MONITORING
vmstat – Displays CPU and memory statistics
top – Real-time process monitoring
free -m – Displays memory usage
uptime – Shows system uptime and load average
SERVICE MANAGEMENT (CRON)
Commands:
sudo systemctl enable cron
sudo systemctl disable cron
systemctl status cron
sudo systemctl stop cron
sudo systemctl start cron
CONCLUSION
This task demonstrates essential Linux process management and system monitoring commands used in operating systems.
AUTHOR
Devi Priya
