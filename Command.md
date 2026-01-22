COMMANDS USED – TASK 5 (PROCESS MANAGEMENT)

PROCESS CREATION
Command:
sleep 300
Description:
Creates a process that sleeps for 300 seconds.

PROCESS LISTING
Command:
ps -eo pid,ppid,stat,cmd
Description:
Displays all running processes with their process ID, parent process ID, state, and command.

PROCESS FILTERING
Command:
ps aux | grep sleep
Description:
Filters and displays processes related to the sleep command.

PROCESS TERMINATION
Command:
kill 
Description:
Terminates the process using its process ID.

VERIFY PROCESS TERMINATION
Command:
ps aux | grep sleep
Description:
Checks whether the sleep process is terminated.

SYSTEM MONITORING COMMANDS
Command:
top
Description:
Displays real-time process and system resource usage.

Command:
vmstat
Description:
Displays memory, CPU, and I/O statistics.

Command:
free -m
Description:
Displays memory usage in megabytes.

Command:
uptime
Description:
Shows system uptime and load average.

SERVICE MANAGEMENT (CRON)
Command:
sudo systemctl enable cron
Description:
Enables the cron service.

Command:
sudo systemctl disable cron
Description:
Disables the cron service.

Command:
systemctl status cron
Description:

Displays the status of the cron service.
Command:
sudo systemctl stop cron
Description:
Stops the cron service.

Command:
sudo systemctl start cron
Description:
Starts the cron service.

AUTHOR
Devi Priya
