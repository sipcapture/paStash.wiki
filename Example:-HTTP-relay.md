paStash can be used to spin up a simple HTTP Relay or Fork w/ optional filters and path routing
```
input {
  http {
    host => 127.0.0.1
    port => 8090
  }
}

output {
  http_post {
    host => ['10.0.0.1','10.0.0.2']
    port => 18090
    path => '#{path}'
  }
}
```