## Installing Logstash

## Testing it out
``` <INSTALL_DIR>/logstash-7.12.0/bin/logstash -e "input { stdin { } } output { stdout {} }"```
## Configuring a simple pipeline

```
input{
    stdin{
    }
}

output {
    stdout{
    }
}
```
Save this as std-in-out.conf file and execute the following command:
```
<LOGSTASH_INSTALL_DIR>/logstash-7.12.0/bin/logstash -f std-in-out.conf
```