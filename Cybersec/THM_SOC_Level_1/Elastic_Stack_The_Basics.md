# Elastic Stack overview
```
not a traditional SIEM, but many SOCs use it like one.

it is a combination of three open-source projects: Elasticsearch, Logstash, Kibana and often also Beats.
```

`ELK` = Elastic stack


# The Elastic Stack Components

### 1) Elasticsearch
 - full-text search + analytics engine
 - for JSON-formatted data
 - stores, analyses and correlates data via RESTful API

### 2) Logstash
 - data processing pipeline (from various sources to various destinations - eg. to Kibana)
 - configurable via config file
 - config file has three sections: input (source), filter (normalization), output (destination)

### 3) Kibana
 - web-based data visualization tool
 - visualization + dashboards
 - graphs, charts, dashboards, infographics, ...

### 4) Beats
 - not always in ELK, but often used
 - collects data from multiple agents (endpoints) and sends it to Elasticsearch

# Practical

### Discover
 - for viewing and filtering the logs

We went to Discover and set both display times to absolute. We viewed logs from Jan 1, 2022 to Feb 1, 2022

We can see
 - logs
 - fields (IPs, usernames, ports, countries, ...)
 - search bar
 - time filter (absolute, relative, now)
 - time interval chart
 - Add filter button (pre-defined filters)

you can create a table by clicking on the `+` sign next to all the field names you want to include.

searching is case-insensitive and interactive (with autocomplete), so we basically do not need to know anything

the language behind that is KQL (Kibana Query Language), sometimes called "Kuery", replacing Lucene query language in Kibana.

enough talk...

search bar lets us filter like this:
 - `NOT action: failed` = exclude failed attempts
 - `UserName : "Emanda"` = related to username Emanda
 - the next filter I made without thinkink
 - + it is very intuitive
 - `not source_state: "New York" and Source_ip : 238.163.231.224`

we can also filter for dates by clicking on the time interval chart (we can click further to drill down to a range of seconds)

the searchbar can also do more complex queries, such as:

`Source_Country: "United States" and (UserName: "James" or UserName: "Albert")`

### visualizations

There is also a Visualize Library

I chose the `Lens` visualization type (drag and drop) and played with it for a bit.

### dashboards

I created a new dashboard. We can add from library of saved visualizations or saved searches or make things from scratch

creating from scratch teleports us to Dashboard -> Create which works same as Discover (where we filtered the logs)


### Closing notes

Brilliant room (its premium though). Kudos to THM!

I really enjoyed working with Elastic Stack, it is very intuitive and easy to use, but retains a lot of power and flexibility. 

It reminds me of SAP Signavio (process mining tool).