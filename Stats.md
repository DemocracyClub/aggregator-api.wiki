Logs are stored in [CloudWatch Insights](https://eu-west-2.console.aws.amazon.com/cloudwatch/home?region=eu-west-2). There are various ways we can slice and dice this. Some useful canned queries are:


### API Requests by token (GET param)

```
fields @timestamp, @message, queryStringParameters.auth_token
| sort @timestamp desc
| filter @message like /(?i)(api\/v1)./ and httpMethod = 'GET'
| stats count() by  queryStringParameters.auth_token
```

### API Requests by token (header)

```
fields @timestamp, @message, headers.Authorization
| sort @timestamp desc
| filter @message like /(?i)(api\/v1)./ and httpMethod = 'GET'
| stats count() by headers.Authorization
```

### Widget Requests by embed page

```
fields @timestamp, @message, queryStringParameters.utm_source
| sort @timestamp desc
| filter @message like /(?i)(api\/v1)./ and httpMethod = 'GET'
| filter queryStringParameters.utm_medium="widget"
| stats count() by queryStringParameters.utm_source
```

Note this is raw number of requests.