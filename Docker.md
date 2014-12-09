- [Using RStudio on Docker](https://github.com/rocker-org/rocker/wiki/Using-the-RStudio-image)

- [R on Docker](https://github.com/rocker-org/rocker/wiki)

# Running on OSX

```
boot2docker up
$(boot2docker shellinit)
docker run -d -p 8787:8787 rocker/hadleyverse
boot2docker ip # look at the ip address
```

Then go to the ip above, port 8787: perhaps `http://192.168.59.103:8787`