Request Tracing Services provides tracing each Servlet request event and informs user when a given amount of threshold time is exceeded while executing that request. Request Tracing Services can be configured through domain.xml as given follows:
```xml
      <request-tracing-service-configuration threshold-value="1" threshold-unit="MILLISECONDS" enabled="true">
        <log-notifier enabled="true"></log-notifier>
      </request-tracing-service-configuration>
```
> The request tracing services integrates with the notification services so in order get log messages printed so `<log-notifier>` should be defined and set `enabled` as `true`.

The main configuration tag is the `<request-tracing-service-configuration>` and it can be placed under `<config name="server-config">` tag. It has the `enabled` attribute, which can be set to either `true|false` and this enables or disables the whole request tracing mechanism. The `threshold-value` and `threshold-unit` defines the threshold value in amount and type of time. So threshold value can be defined as _30_ and _SECONDS_ or _2_ and _MINUTES_.

Currently request tracing can be trigged via servlet call and calls to EJB methods will also be intercepted and logged. A pretty-printed version of a sample log is given below. [CargoTracker-J12015](https://github.com/smillidge/CargoTracker-J12015) is used for request trace testing purposes. Each request tracing starts with a servlet call and a parent request event with the alarmType = TRACE_START get created and added to the event log. This event gets assigned as a parent event and for every trace event that get captured until the tracing of the servlet call will have their conversation id set as the id of that parent event.
```
Request execution exceeded the given threshold - 
RequestEvent{
	alarmType=TRACE_START, 
	id=4562399a-d46b-4251-b502-d443c8e3b233, 
	conversationId=null, 
	server='payaradomain', 
	domain='server', 
	timestamp=1460724160958, 
	elapsedTime=null
}
ServletRequestEvent{
	url='http://localhost:8080/cargo-tracker/public/track.xhtml', 
	formMethod='POST', 
	headers={
		content-length=[464], 
		referer=[http://localhost:8080/cargo-tracker/public/track.xhtml], 
		accept-language=[en-us], 
		cookie=[__utma=111872281.803484420.1429202966.1429202966.1429274321.2; JSESSIONID=9f14bdfa35e177c0daffdc0ea4b1], 
		origin=[http://localhost:8080], 
		faces-request=[partial/ajax], 
		accept=[application/xml, text/xml, */*; q=0.01], 
		host=[localhost:8080], 
		x-requested-with=[XMLHttpRequest], 
		content-type=[application/x-www-form-urlencoded; charset=UTF-8], 
		connection=[keep-alive], accept-encoding=[gzip, deflate], 
		user-agent=[Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_4) AppleWebKit/601.5.17 (KHTML, like Gecko) Version/9.1 Safari/601.5.17]
	}, 
	RequestEvent{
		alarmType=SERVLET, 
		id=fd40f1a2-0ad8-46a3-a540-28d4e9aa993a, 
		conversationId=4562399a-d46b-4251-b502-d443c8e3b233, 
		server='server', 
		domain='payaradomain', 
		timestamp=1460724160958, 
		elapsedTime=38
	}
} 
RequestEvent{
	alarmType=TRACE_END, 
	id=7d26f11c-95f3-47d3-b0ac-3a5fb326fcde, 
	conversationId=4562399a-d46b-4251-b502-d443c8e3b233, 
	server='payaradomain', 
	domain='server', 
	timestamp=1460724160996,
	elapsedTime=null
}
```