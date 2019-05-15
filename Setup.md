## Testing Setup

With `dnsmasq` handling a new TLD that we use just for testing, for example .anti, you have the following
in `/usr/local/etc/dnsmasq.conf`:

`address=/.anti/127.0.0.1`

Once verified that you can resolve `anything.goes.to.anti`, you need a wildcard certificate for your phishing domain.


For testing purposes it's more than enough this awesome tool: [mkcert](https://github.com/FiloSottile/mkcert).
_"A simple zero-config tool to make locally trusted development certificates with any names you'd like"_


Once certificates are sorted, just include them within the configuration file:

```json
"tls": {
    "enabled": true,
    "expand": false, 
    "certificate": "./config/phishing-cert.pem",
    "key": "./config/phishing-key.pem",
    "root": "./config/phishing-rootCA.pem",
}
```

or Base64 encode the certificates: 

```
alias cert2base64='awk '\''{printf "%s\\n", $0}'\'' '
cert2base64 <certificate.pem> | pbcopy
```
and paste in their JSON fields:
```json
"tls": {
    "enabled": true,
    "expand": false, 
    "certificate": "-----BEGIN CERTIFICATE-----[...]]", 
    "key": "-----BEGIN RSA PRIVATE KEY-----[...]",
    "root": "-----BEGIN CERTIFICATE-----[...]"
}
```

## Public Setup

In real life you need a certificate from a public CA unless somehow your targets already trust your custom CA.
An free option is to use LetsEncrypt. Once you obtained your wildcard certificate, just point the key and certificate material to the config file in the same way as described in the [Testing Setup](#testing-setup).

Similarly, `dnsmasq` is not an option, so you will need to tune the DNS Zone file of your phishing domain
(which you partially already did to get the LetsEncrypt, see `A` record) in order to have
a wildcard `CNAME` like the following:

```
* 10800 IN CNAME phishing.anti.
```
