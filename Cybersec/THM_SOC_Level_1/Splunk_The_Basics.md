# Splunk
```
one of the leading SIEM solutions on the market
```

|question|Splunk answer|
|-|-|
|where?| in Splunk|
|what is processed?| network and machine logs|
|what can we do?| collect, analyze, correlate|
|benefits?| better visibility, faster detection|

# Splunk components

`SPL` = search processing language, the query language used in Splunk to search and analyze data.

basic components:

|components|description|
|-|-|
|Forwarder|collects data from endpoints and sends them to indexer|
|Search Head|allows users to search and analyze data using SPL|
|Indexer|processes incoming data (from forwarders) and stores it as searchable events|

We uploaded VPN_logs.json in the Add Data section. We gave it a new index, with the name `vpn_logs`.

### some SPL commands

how many events are in the log?

```
index=vpn_logs   
|  stats count
```

How many log events were captured by user "USER" ?

```
index=vpn_logs
| spath
| search UserName="USER"
| stats count
```

logs for a specific source IP:

```
index=vpn_logs
| spath
| search Source_ip="107.14.182.38"
```

which username is associated with a specific source IP?

```
index=vpn_logs
| spath
| search Source_ip="107.14.182.38"
| stats values(UserName) as UserName count
```


