## masscan

Turn an ndjson `masscan` output into an json object index by IPs:

```sh
jq -s 'reduce .[] as $e ({}; . + {($e.ip):(.[$e.ip] + $e.ports)})' < masscan.ndjson
```

It essentially turn

```ndjson
{
  "ip": "1.1.1.1",
  "ports": [
    {
      "port": "11"
    }
  ]
}
{
  "ip": "2.2.2.2",
  "ports": [
    {
      "port": "21"
    }
  ]
}
{
  "ip": "1.1.1.1",
  "ports": [
    {
      "port": "12"
    }
  ]
}
```

into:

```ndjson
{
  "1.1.1.1": [
    { "port": "11" },
    { "port": "12" }
  ],
  "2.2.2.2": [
    { "port": "21" }
  ]
}
```