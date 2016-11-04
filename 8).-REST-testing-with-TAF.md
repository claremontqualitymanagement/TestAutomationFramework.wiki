# REST testing with TAF

One of the most common methods for communicating between systems or between parts of a system is through REST. It is a stateless HTTP mechanism for transfering data. Almost all REST based communication has XML or JSON as data formats.

Since REST is HTTP based (a protocol created for text transfering) it uses the PUT, GET, POST, or DELETE methods of the HTTP protocol to insert, update, query or delete data in the service at the other end.

TAF utilizes the third party library OkHttp3 for HTTP support and the JSON library of Java itself for JSON management. The choice of OkHttp3 was based on it's ease of implementation, and for it being quite light-weight. The choice of JSOn library was out of laziness.
***
