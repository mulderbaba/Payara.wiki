Notification Services provide disseminating of notification events through various channels that are being created by [Request Tracing Services](https://github.com/mulderbaba/Payara/wiki/Request-Tracing-Services) and/or [Health Check Services](https://github.com/mulderbaba/Payara/wiki/Health-Check-Services-Configuration). Currently Notification Services integrate with log notification mechanism and it can be configured through domain.xml as given follows:
```xml
      <notification-service-configuration enabled="true">
        <log-notifier-configuration enabled="true" />
      </notification-service-configuration>
```
The main configuration tag is the <notification-service-configuration> and it can be placed under <config name="server-config"> tag. It has only one attribute named `enabled`, which can be set to either `true|false` and this enables or disables the whole notification distributing. `<log-notifier-configuration>` registers log notifier service to the pub-sub model of notification services where it subscribes for each log notification event that would get published either by health check services or request tracing services.