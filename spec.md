# Copbot

## Motivation

Reminds me when to cop, with links.

## Commands

### remind

```
remind <timestamp> <url> <description>
```

Timestamp is RFC3339. Description is optional.

## Infrastructure

![infrastructure](https://www.lucidchart.com/publicSegments/view/27f35eea-cbb6-47cc-aaa4-99a953572ec2/image.png)

### Limits

* [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/limits.html)
* [SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-limits.html)

## Message format

### User messages

Tbd

### [Inbound messages](https://discordapp.com/developers/docs/resources/channel#message-object)

Chatter should only write a message to SQS if the bot was mentioned in the message. Messages sent via webhook will be dropped by chatter.

```json
{
  "message_timestamp": "2017-07-11T17:27:07.299000+00:00",
  "raw_message": "<contents of message>",
  "discord_context": {
    "discord_user": "<discord user snowflake>",
    "discord_message_id": "<discord message snowflake>",
    "discord_channel_id": "<discord channel snowflake>"
  }
}
```

### Payload to handler lambda

```json
{
  "message_timestamp": "2017-07-11T17:27:07.299000+00:00",
  "raw_message": "<contents of message>",
  "message": {
     "command": "<command>",
     "arguments": ["arg1", "arg2", "arg3"]
  },
  "discord_context": {
    "discord_user": "<discord user snowflake>",
    "discord_message_id": "<discord message snowflake>",
    "discord_channel_id": "<discord channel snowflake>"
  }
}
```