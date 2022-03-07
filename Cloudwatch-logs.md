[Production logs in AWS Cloudwatch](https://eu-west-2.console.aws.amazon.com/cloudwatch/home?region=eu-west-2#logsV2:log-groups/log-group/$252Faws$252Flambda$252Frepairs-hub-frontend-production)

## POST requests

At the time of writing, POST request payloads appear as as integer array (Buffer) rather than a searchable string.

Part of the logged response will look something like this:

```
"data":{"type":"Buffer","data":[123,34,114,101,108,97,116,101,100 ...
```

This means you cannot search directly in the logs for a payload string.

There is a semi-workaround which is to run a Node terminal session and convert the string you want to search on to a buffer, or vice versa.

### Find payload string from a logged POST request Buffer

1. Copy the entire payload array from the logged payload
2. Open a node terminal
3. Run the command below, replacing the copied array

`Buffer.from(<PAYLOAD BUFFER ARRAY>).toString()`

Example:

```
Buffer.from([123,34,119,111,114,107,79,114,100,101,114,82,101,102,101,114,101,110,99,101,34,58,123,34,105,100,34,58,34,49,48,48,54,53,56,54,55,34,44,34,100,101,115,99,114,105,112,116,105,111,110,34,58,34,34,44,34,97,108,108,111,99,97,116,101,100,66,121,34,58,34,34,125,44,34,106,111,98,83,116,97,116,117,115,85,112,100,97,116,101,115,34,58,91,123,34,116,121,112,101,67,111,100,101,34,58,34,55,48,34,44,34,111,116,104,101,114,84,121,112,101,34,58,34,99,111,109,112,108,101,116,101,100,34,44,34,99,111,109,109,101,110,116,115,34,58,34,87,111,114,107,32,111,114,100,101,114,32,99,108,111,115,101,100,32,45,32,32,45,32,66,111,110,117,115,32,99,97,108,99,117,108,97,116,105,111,110,34,44,34,101,118,101,110,116,84,105,109,101,34,58,34,50,48,50,50,45,48,51,45,48,49,84,49,57,58,52,49,58,48,48,46,54,50,55,90,34,44,34,112,97,121,109,101,110,116,84,121,112,101,34,58,34,66,111,110,117,115,34,125,93,125]).toString()

'{"workOrderReference":{"id":"10065867","description":"","allocatedBy":""},"jobStatusUpdates":[{"typeCode":"70","otherType":"completed","comments":"Work order closed -  - Bonus calculation","eventTime":"2022-03-01T19:41:00.627Z","paymentType":"Bonus"}]}'
```

### Find Buffer array from string you want to search on

1. Open a Node terminal
2. Create an array, supplying a string of interest, and iterate through entries in the Buffer

```
let bufferArray = [];

for(const pair of Buffer.from(<STRING OF INTEREST>).entries()) { bufferArray.push(pair[1]) }
```

3. Print the array and copy the result

```
bufferArray.toString()
```

4. Search using this string as a partial match

Example

```
let bufferArray = []

for(const pair of Buffer.from('{"workOrderReference":{"id":"10071128"').entries()) { bufferArray.push(pair[1]) }

> bufferArray.toString()
'123,34,119,111,114,107,79,114,100,101,114,82,101,102,101,114,101,110,99,101,34,58,123,34,105,100,34,58,34,49,48,48,55,49,49,50,56,34'
```
