NLogger is configured in the App.Config or Web.config file, as appropriate for the project.

The following should be added to the configSections node:

    <section name="nLogger" type="NLogger.NLoggerSection, NLogger" allowDefinition="Everywhere" allowLocation="true" />

An nLogger config section can then be added.

    <nLogger logLevel="Info">
    </nLogger>

The logLevel is defined in the [LoggingLevel](/Lethrir/NLogger/blob/master/NLogger/NLogger/LoggingLevel.cs) enum.

The maxSize is the max file size in KB a log may be written to. The logger will keep the latest log files, with a maxFiles used to define how many to keep. incrementCurrent false makes the logger write to the .log file and older files becoming log.1, log.2 etc. If incrementCurrent is set to true, the log files will increment in number and the highest number will be the latest file.

The nLogger section should contain a child node to dictate whether to log to the Windows Event Log or to file.

## File Configuration

    <file path="C:\Logs\LogName.log" maxSize="100" maxFiles="3" incrementCurrent="true" />

## Windows Event Log Configuration

    <eventLog source="WorkerName" />