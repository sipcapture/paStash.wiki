HTTP Relay w/ path routing
```
input {
  http {
    host => 127.0.0.1
    port => 8080
  }
}

output {
  http_post {
    host => 10.0.0.1
    port => 18090
    path => #{path}
  }
}
```