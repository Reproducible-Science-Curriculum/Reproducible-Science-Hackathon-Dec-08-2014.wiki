# Running on OSX

```
boot2docker up
$(boot2docker shellinit)
docker run -d -p 8787:8787 rocker/hadleyverse
```