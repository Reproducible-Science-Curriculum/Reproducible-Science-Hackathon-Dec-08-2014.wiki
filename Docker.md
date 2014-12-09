# Running on OSX

```
boot2docker up
unset DOCKER_TLS_VERIFY
export DOCKER_HOST=tcp://192.168.59.103:2375
unset DOCKER_CERT_PATH
docker run -d -p 8787:8787 rocker/hadleyverse
```