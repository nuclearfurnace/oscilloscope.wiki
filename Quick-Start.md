# Getting Oscilloscope configured

Oscilloscope uses two separate forms for configuration: the default Dropwizard configuration, and [Archaius](https://github.com/Netflix/archaius) for the more dynamic bits.  In almost all cases, the Dropwizard configuration can stay as is.  The only configuration we need for sure is the Archaius one, so we'll be generating a `config.properties` file to use.  This is a simple `name.of.my.key = value_here` format, so no sweat!

(If you can't have Oscilloscope running HTTP on port 8080, then you can tweak its `oscilloscope.yaml` configuration.  Dropwizard has a great [configuration reference](http://www.dropwizard.io/0.9.1/docs/manual/configuration.html) that goes over all the possible values)

## Prep work: create a configuration file

Go ahead and create a file called `config.properties` somewhere.  We'll be referencing its path directly when running Oscilloscope, so location is not important right now.

## Choose Your Own Adventure: discovery providers

Discovery providers are Oscilloscope's way of finding Hystrix-enabled clusters.  These can be statically configured lists, or more dynamic, using services like Consul or directly querying ELBs in EC2.  Below is a list of the supported discovery providers and all the necessary configuration -- for Oscilloscope and any prerequisites -- for each of them.  You can use multiple providers at the same time.

### Static

This mode takes a statically defined list of cluster names, and a statically defined list of hosts for each of those cluster names.

You'll need to add the `static` provider to your list of providers ([oscilloscope.discovery.providers](https://github.com/nuclearfurnace/oscilloscope/wiki/Configuration#oscilloscopediscoveryproviders)) to load the provider.

Next, you'll have to set the list of clusters you want to expose and the list of hosts in each of those clusters: [oscilloscope.discovery.providers.static](https://github.com/nuclearfurnace/oscilloscope/wiki/Configuration#oscilloscopediscoveryprovidersstatic).

If your service cluster is serving over HTTP, with the Hystrix endpoint at `/hystrix.stream`, then you're done.  If it serves HTTPS, or has the Hystrix endpoint at a different path, you'll need to tweak the URI template used: [oscilloscope.discovery.providers.static.uri_template](https://github.com/nuclearfurnace/oscilloscope/wiki/Configuration#oscilloscopediscoveryprovidersstaticuri_template).

Since this provider is defined statically, there's nothing else you need here.