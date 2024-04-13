<img src="https://ribboncommunications.com/themes/custom/ribbon/images/logo.png">



## RIBBON/SONUS Monitoring Profile
This example recipe can ingest SBC monitoring profile messages (Extended SIP) and extract/encapsulate messages back to a HEP Capture Server such as HOMER or HEPIC for use cases where encrypted TLS communication is unavailable off-the-wire for monitoring and troubleshooting purposes.

### Dependencies
* HOMER or HEPIC capture server
* Ribbon/Sonus SBC with _Monitoring Profile_ support
* NodeJS and paStash need to be installed before execution


#### NPM
```
# sudo npm install -g @pastash/pastash
```

## PaStash Recipe

* `syslog` input on port `9514`
* `sonus` filter to parse TRC events
* `hep` output to port `9063`

Save the following recipe to a readable location, ie: `/etc/pastash_sonus_monitoring.conf`

```
input {
    udp {
        host => 0.0.0.0
        port => 8002
    }
}

filter {
    regex {
        regex => /srcIp: ([0-9.]+):([0-9]+)/
        fields => [srcIp, srcPort]
    }

    regex {
        regex => /destIP: ([0-9.]+):([0-9]+)/
        fields => [dstIp, dstPort]
    }

    compute_field {
        field => 'payload'
        value => '#{message}'
    }
}

output {
    stdout {}
    hep {
        host => HEP-SERVER-ADDRESS
        port => 9063
        hep_id => 2233
        hep_type => 1
        hep_protocol => 6
        hep_ip_family => 2
    }
}
```

### Run as Service
Install `add-to-systemd` utility with npm
```
npm install -g add-to-systemd
```

Add a pastash service to systemd _(will start it on boot)_
```
add-to-systemd pastash-sonus "$(which pastash) --config_file=/etc/pastash_sonus_monitoring.conf"
```

Use systemctl to manage the service
```
systemctl start pastash-sonus
```

-------------

![image](https://github.com/sipcapture/paStash/assets/1423657/6c3b9794-8c48-48ba-a47c-68ff76ac263b)

### SBC Settings

From your SBC management, browse to the `Monitoring Profile` from the `All` category

![image](https://github.com/sipcapture/paStash/assets/1423657/be3940c0-3578-4163-be45-ee41cb2d1a95)

Add a Monitoring profile pointing at the `IP`:`PORT` configured for your `HEP` paStash instance.

![image](https://github.com/sipcapture/paStash/assets/1423657/af6d7e75-8f0b-462c-a0e6-a0085c76a7f9)

* Save and Apply your settings

#### Headers
In order for the packets to retain the correct network addresses, enable the `srcIp` and `dstIp` headers

![image](https://github.com/sipcapture/paStash/assets/1423657/c39515f3-f861-48b7-942c-6b3144da53a8)

![image](https://github.com/sipcapture/paStash/assets/1423657/203adbb1-b4e7-4296-a095-ca60b732c334)

* Save and Apply your settings

> In case of issues adding headers, please `disable`/`enable` the monitoring profile prior to it activating 

-------------

### Validate

Login to your HOMER or HEPIC instance and look for any session originating from enabled SBCs Monitoring Profile

### Notes

- Add precise timestamping enabling the timestamp header
- Add and extract additional information from extra headers
