# Logging and alerts

- [Logging and alerts](#logging-and-alerts)
  - [File logging](#file-logging)
  - [Telegram logging](#telegram-logging)
- [Alerts and notifications](#alerts-and-notifications)

## File logging

Logging is performed using the `logging` library. The logs are saved `LOCALPATH` defined in the configuration file. The logs are written to the file `log`. The logs are rotated by size: the maximum size of the log is 100Mb. The logs are backed up 10 times. 

## Telegram logging

Also, the critical logs are sent to the Telegram channel. The Telegram channel and Telegram bot are defined in the configuration file.

# Alerts and notifications

The system is able to send alerts and notifications to the maintainers. All alerts and notifications are sent to the Telegram channel. The following alerts and notifications are implemented:
- Febus's DAS sender is not sending data and/or HUJI receiver and concatenator is not receiving data
- HUJI receiver and concatenator is not concatenating data (due to the unexpected error during the concatenation process)
- HUJI receiver and concatenator is not transferring data to the HUJI cluster
- Internal storage of the HUJI receiver and concatenator and/or HUJI NAS is nearly full
- HUJI receiver and concatenator is not able to connect to the HUJI NAS
- HUJI receiver and concatenator is not able to connect to the HUJI cluster