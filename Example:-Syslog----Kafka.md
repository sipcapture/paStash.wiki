# Syslog to Splunk

Basic Syslog to Splunk Cloud exporter:

```
input {
  udp {
    host => 0.0.0.0
    port => 1514
    type => "custom"
  }
}

filter {}

output {
  kafka{
    topic => "hepic"
    kafkaHost => "some_url_here"
    debug => true
  }
}
```



