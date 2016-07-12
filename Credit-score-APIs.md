Let's do a POST method to get a credit score

## Input is CSV file's content

#### Target url:
```
https://creditscore.finsify.com/?f=csv&uid=user_id&request_id=some_reqid
```

#### CSV format

Input csv file describes user's transactions in format:
```
date,message,amount
```

All we need is write csv content to post request to target url

## Input is json object

#### Target url
```
https://creditscore.finsify.com/?f=json&request_id=some_reqid
```

#### Json objects
```
{
  "uid": "tungmeo",
  "transactions": [
    {
      "timestamp": -61654114800000,
      "message": "So du dau ki",
      "amount": 1.006889E7
    },
    {
      "timestamp": 1459962000000,
      "message": "RUT TIEN ATM LIEN MINH",
      "amount": -1000000.0
    }
    ...
  ]
}
```

Object's fields can be extended. All we need is write this json to post request to target url

## Output

Output should look like
```
{
  "request": {
    "request_id": "abc"
  },
  "response": {
    "incomeScore": 730,
    "outcomeScore": 738,
    "balanceScore": 656,
    "transactionScore": 561,
    "creditScore": 679
  }
}
```

Object's fields can be extended.