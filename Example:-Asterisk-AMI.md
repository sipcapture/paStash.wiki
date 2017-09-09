## Asterisk AMI

The ```ami``` plugin is used to get events from [Asterisk AMI](https://wiki.asterisk.org/wiki/display/AST/Asterisk+13+AMI+Events). 


```
input {
  ami {
    host => "127.0.0.1"
    port => 5038
    user => "admin"
    pass => "admin"
  }
}

output {
  stdout {}
}
```