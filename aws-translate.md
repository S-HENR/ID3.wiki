# AWS Translate

## Description

AWS Translate is a product available on the cloud platfrom Amazon Web Services.
The service allows to provide a translation in a very short time, from anywhere in the world, due the large number of 16 regions (Whole europe, USA, Indonesia & more) equipped with AWS datacenters.
On top of that, the service covers translation to up to 71 different languages, and has a pay-as-you-go model pricing.

The technology itself is based on a neural network, allowing to capture the whole context of the sentence. AWS translate exposes an API that can you can query to translate your sentences, without specifying the original language since it's automatically detected

## Choice

Because of a precedent satisfying experience with AWS services, we chose to use AWS Translate to create a translation service in our project. Further more, the advantageous pay-as-you-go pricing model also has a free tier, allowing us to translate up to 2 million characters per months for free, for a limited time of 12 months.

After that, it costs 15$ per million of characters

## Implementation

Because we had started implementing a service oriented architecture, we kept doing so, and created the translator service.

The translator service exposes an REST API which dials directly with the AWS Translate API. 

We could have communicated with the AWS Translate service directly from the web client, but we wanted to keep this service-oriented building approach, and the business capability of the translating service was clearly defined : provide a translation for the form and the welcome page.

The translator service acts then as an intermediary between the AWS Translate service, and the web client.

**Web Client** => **Translator Service** => **AWS Translate**

This implementation might seem a bit "too much", but gave us one great advantage.

Since the translating queries are numerous and often quite the same (translate the homepage, and the same form each time), and that we wanted to avoid a over-billing for the use of AWS Translate service, we implemented a 5 days caching on our own translating service.

This means that when a translating request comes to our service, it will first look in the cache if the request has already been made. If so, it won't query the AWS translate service but use the cached response.

If the query hasn't already been made, then it will dial with the AWS Translate service, and save the query+response association.

This allows to achieve a great performance when requesting a translation, without an expensive billing for using this AWS product.