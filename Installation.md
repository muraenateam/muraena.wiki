## Compiling from Sources

In order to compile muraena from sources, make sure that:

* You have a correctly configured **[Go >= 1.12](https://golang.org/doc/install)** environment.
* `$GOPATH` is defined and `$GOPATH/bin` is in `$PATH`.

Once you've met this conditions, you can run the following commands to compile muraena:

```bash
go get github.com/muraenateam/muraena
cd $GOPATH/src/github.com/muraenateam/muraena
make build 
```

## Running the beast

Muraena comes with a [Makefile](https://github.com/muraenateam/muraena/blob/master/Makefile), so just:

`make build`

After you go build, make sure the certs are there, set the 'destination' in the default config file in config/config.json, then just start it:

`sudo ./muraena`

The target destination is crawled, and a new config file is created based on the name of the 'destination'
configuration option. You can already proxy through Muraena at this stage,
but it is recommended that you double-check the generated configuration to see
if the crawler did not miss any important origins which are external to your main proxied domain.
Once you are satisfied with the generated config file, start with:

`sudo ./muraena -c your_config.json`
