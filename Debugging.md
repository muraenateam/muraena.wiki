## MiTM Muraena

Extra support for debugging the proxy. If `HTTP_PROXY` or `HTTPS_PROXY` env variables are defined all the proxy 
traffic will be forwarded to the defined proxy if `-debug` switch is set. 

```
sudo -E http_proxy=127.0.0.1:8080 ./muraena -debug true -config yourconfig.json
```