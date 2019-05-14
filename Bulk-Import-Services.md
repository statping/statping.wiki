```csv
name,domain,expected,expected_status,interval,type,method,post_data,port,timeout,order,allow_notifications,public,group_id,headers,permalink
Bulk Upload,http://google.com,,200,60s,http,get,,,60s,1,true,true,,Authorization=example,bulk_example
```

- `interval` must be in time.Duration format. (`60s` is 60 seconds, `2m` is 2 minutes, `1h` is 1 hour)
- `timeout` must be in time.Duration format. (`60s` is 60 seconds, `2m` is 2 minutes, `1h` is 1 hour)
