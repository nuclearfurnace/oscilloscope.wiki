## Preface

All configuration is based off of [Archaius](https://github.com/Netflix/archaius), and so we use `config.properties`.  You can edit this file ahead of time, and move it into the `resources` folder so it's present when building a fat JAR.  Alternatively, you can specify the path to it on the command line so that it can be polled for updates.

More information can be found here: [Using a local file as the configuration source](https://github.com/Netflix/archaius/wiki/Getting-Started#using-a-local-file-as-the-configuration-source).  It is also possible to point Archaius as database sources, etc, but we won't cover that here.

In general, the format to follow is:

    name.of.key = value

## Oscilloscope Configuration

### `oscilloscope.discovery.providers` (comma-separated)

Controls which discovery providers are loaded.  A discovery provider is a particular method of finding available clusters: ELBs, Consul, statically configured, etc.

Available providers:
- static
- consul
- elb

Example usage:

    oscilloscope.discovery.providers = consul,elb