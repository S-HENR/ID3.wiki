# AWS Translate

## Description

[AWS Translate](https://aws.amazon.com/translate/) is a product available on the cloud platform Amazon Web Services.
The service allows to provide a translation in a very short time, from anywhere in the world, due the large number of [16 regions (Whole europe, USA, Indonesia & more)](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/?nc1=h_ls) equipped with AWS datacenters.
On top of that, the service covers translations between 71 different languages, and has a pay-as-you-go model pricing.

The technology itself is based on a neural network, allowing to capture the whole context of the sentence. AWS translate exposes an API that can you can query to translate your sentences, without specifying the original language since it's automatically detected.

## Choice

Because of a precedent satisfying experience with AWS services, we chose to use AWS Translate to create a translation service in our project. 

Further more, the advantageous pay-as-you-go pricing model also has a free tier, allowing us to translate up to 2 million characters per months for free, for a limited time of 12 months.

After that, it costs 15$ per million of characters.

So in short, we selected AWS Translate because of :
- The high availability of the service.
- The great number of languages covered.
- The advantageous pricing model.
- The neuron-network technology, which from our tests, gave the best results.

## Implementation

Because we had started implementing a service oriented architecture, we kept doing so, and created another service that we named "translator service".

The "translator service" exposes an REST API modeled for our needs, and dials directly with the AWS Translate API behind the curtains. 

We could have communicated with the AWS Translate service directly from the web client, but we wanted to keep this service-oriented building approach, and the business capability of the translating service was clearly defined : provide a translation for the form and the welcome page.

This approach allow us to keep each codebase clean, and organized around business capabilities.

The translator service acts then as an intermediary between the AWS Translate service, and the web client.

**Web Client** => **Translator Service** => **AWS Translate**

<div align='center'>
<img src="IA_ARCHI-Page-2.png">
</div>

This implementation might seem a bit "too much" at first sight, but gave us one great advantage.

Indeed, since the translating queries made by the web-client are numerous and often quite the same (translate the homepage, and the same form each time), and that we wanted to avoid a over-billing for the use of the AWS Translate service, we implemented a 5-days-caching in our own translating service.

This means that when a translating request comes to our "translator service", it will first look in the cache if the request has already been made. If so, it won't query the AWS translate service but use the cached response.

If the query hasn't already been made, then it will dial with the AWS Translate service, and save the query+response association in the cache.

This allows to achieve a great performance when requesting a translation, along with a better control of our AWS billing.

### Technical details

The translator service has been built with a NodeJS framework called [NestJS](https://nestjs.com/). The choice of this framework was purely personal, and for the sake of implementing a service with a different language than Go (already used for the postgre service) and Python (already used for the id3 service).

NestJS allows to nicely build webServices with a rigorous type control, and is packaged with a lot of tools that allow to nicely handle exceptions.

Just as the other service, the service is packed up as a Docker image, and orchestrated with the rest of the services thanks to Docker Swarm.

The documentation of the "translator service" is available in the `Readme.md` at the root of the `translator/` folder.