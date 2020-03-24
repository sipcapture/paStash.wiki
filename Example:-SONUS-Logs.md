<img src="https://ribboncommunications.com/themes/custom/ribbon/images/logo.png">

## RIBBON/SONUS Logs
This example recipe parse, reassemble and convert Ribbon/Sonus SBC (TRC) logs back into IP/SIP/HEP types, shipped to a HEP Capture Server such as HOMER or HEPIC for use cases where encrypted communication is unavailable off-the-wire for monitoring and troubleshooting.

### Dependencies
* NodeJS 10.x+ and paStash need to be installed before execution


#### NPM
```
# sudo npm install --unsafe-perm -g @pastash/pastash @pastash/filter_app_sonuslog
```


## Recipe
Save the following recipe to a readable location, ie: `/path/to/pastash_sonus.conf`

* To read an existing file from the beginning, uncomment the `start_index` option

```
input {
  file {
    path => "/var/log/sonus-log.TRC"
    #    start_index => 0
  }
}

filter {
  app_sonuslog {}
}

output {
  stdout{}
  if [rcinfo] != 'undefined' {
        hep {
          host => '127.0.0.1'
          port => 9063
          hep_id => 2222
          hep_type => 1
        }
  }
}
```

## Usage
```
pastash --config_file=/path/to/pastash_sonus.conf
```

<!--
### Raw Logs
```
[2017-07-27 10:46:40,281] 5993 0001 com.sonus.sbc.sip DEBUG (TransportLayer.cpp:733) - 0x41828600 sending from [10.3.2.1]:38058 to [10.5.4.3]:5060 GCID=2115, size=1038 over 00TCP25063-38058 attempt(1) (If:14031) ln(828):
...
OUTBOUND SIP
...
[2017-07-27 10:46:40,947] 6004 0001 com.sonus.sbc.sip DEBUG (TransportLayer.cpp:979) - DataReadCB: Incoming message on [10.3.2.1]:38058 from [10.5.4.3]:5060 size=728, data: 0x4181cb58, current chunk: 0
...
INBOUND SIP
...
```

-->

-------------------


<img src="https://ribboncommunications.com/themes/custom/ribbon/images/logo.png">

## Streaming Version

### Sender/Forwarder
On the Log originating SBC (10.0.0.2) deploy the following paStash sender:
```
input {
  file {
    path => "/var/log/sonus-log-*.TRC"
    #    start_index => 0
  }
}

output {
  udp {
    host => 10.0.0.2
    port => 9099
  }
}

```

### Receiver
On the receiving end (10.0.0.2) deploy the following paStash receiver:
```
input {
  udp {
    host => 0.0.0.0
    port => 9099
  }
}

filter {
  app_sonuslog {}
}

output {
  if [rcinfo] != 'undefined' {
        hep {
          host => '127.0.0.1'
          port => 9063
          hep_id => 2222
          hep_type => 1
        }
  }
}
```
### Syslog Receiver
As an alternative, Syslog can be used to receive TCP logs from the Sender:
````
input {
  udp {
    host => 0.0.0.0
    port => 9514
    type => syslog
  }
}
```

