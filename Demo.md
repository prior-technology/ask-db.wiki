# Ask DB Demo

## Layers

### ask-db-demo-js

Page which allows users to select a topic, ask a question, and show answers to the question

### ask-db-api

A .NET application which provides an API to clients. Responsible for maintaining credentials to access provider APIs, logging, and making answers to questions available asynchronously.

Typical interaction with a browser would be 
GET /topics
POST /question
GET /question/123/answer

Alternatively it may make sense to accept messages using SignalR

### ask-db-console

Console application from prototype which supports indexing documents.

### Persistence Layer

Azure Table Storage initially - but interchangeable
