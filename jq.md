## Aggregate by key

```sh
jq -s 'reduce .[] as $e ({}; . + {($e.key):(.[$e.key] + [$e.value])})'
```

tuns:

```json
{
  "key": "1",
  "value": "1.1"
}
{
  "key": "2",
  "value": "2.1"
}
{
  "key": "1",
  "value": "1.2"
}
```

into:

```json
{
  "1": [
    "1.1",
    "1.2"
  ],
  "2": [
    "2.1"
  ]
}
```