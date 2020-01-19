### Settings
Determine the directory in which the bot is located, from where it should be started. In addition, you can set the time when it should be checked again whether the bot is still running or not - specified in seconds!

See **Mission-Chief.Bot.sh**
```
# declare the base directry to the bot
BaseDirectory="test"

# declare the timeout for checking if process is terminated
TimeoutValidation=60
```

In order for the service to work properly, the file path to the SH file must be specified. Please note where you upload the file and give the path to the directory!

See **mission-chief.service**. <u>**DO NOT FORGET**</u> to copy the service-file to directory `/etc/systemd/system`.
```
[Service]
WorkingDirectory=/root
```

### Start the service
If you have edited all files accordingly, you can start the service and check the status with the following command in the console.

```
service mission-chief start
service mission-chief status
```