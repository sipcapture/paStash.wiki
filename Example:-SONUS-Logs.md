<img src="https://ribboncommunications.com/themes/custom/ribbon/images/logo.png">



## RIBBON/SONUS Logs
This example recipe parse, reassemble and convert Ribbon/Sonus SBC (TRC) logs back into IP/SIP/HEP types, received as Syslog TCP and shipped back to a HEP Capture Server such as HOMER or HEPIC for use cases where encrypted communication is unavailable off-the-wire for monitoring and troubleshooting.

### Dependencies
* Sonus SBC _(ie: SBC 5400)_
* NodeJS 10.x+ and paStash need to be installed before execution


#### NPM
```
# sudo npm install --unsafe-perm -g @pastash/pastash @pastash/filter_app_sonuslog
```

## PaStash Recipe

* `syslog` input on port `9514`
* `sonus` filter to parse TRC events
* `hep` output to port `9063`

Save the following recipe to a readable location, ie: `/path/to/pastash_sonus.conf`

```
input {
  tcp {
    host => 0.0.0.0
    port => 9514
    type => syslog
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

#### Timestamping
If your SBC emits logs with UTC Timestamps instead of USEC strings, use the following additional setting:

`[Tue, 18 Aug 2020 15:23:49 GMT] ERROR <147> 1 2020-08-18T11:23:55.759395-04:00 kvs1-swe-1-access-b SBC ...`
```
filter {
  app_sonuslog {
    type => 1
  }
}
```


## Usage
```
pastash --config_file=/path/to/pastash_sonus.conf
```

To configure as a service, please follow [this guide](https://github.com/sipcapture/paStash/wiki/pastash-service#running-as-node-service)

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
<img src="https://user-images.githubusercontent.com/1423657/77471402-8222b200-6e12-11ea-8492-4d72be1930a1.png" width=600>

## SBC Configuration
[Configure](https://support.sonus.net/display/SBXDOC82/Platform+Rsyslog+-+Servers) your Ribbon/Sonus SBC to emit [TCP Syslog](https://support.sonus.net/display/SBXDOC82/Platform+Rsyslog+-+Servers) events towards our paStash receiver.

* On the SBC main screen, browse to:
  * All > OAM > Event Log > Platform Rsyslog > Servers
* Edit the parameters for `Server1` pointing to the `IP`:`PORT` of your paStash instance.

```
set oam eventLog typeAdmin trace servers server1 syslogRemoteHost 10.0.0.1 syslogRemotePort 9514 syslogRemoteProtocol TCP
set oam eventLog typeAdmin trace syslogState enabled
```

![image](https://user-images.githubusercontent.com/1423657/77470669-5b17b080-6e11-11ea-88fe-149b0e1928b2.png)
