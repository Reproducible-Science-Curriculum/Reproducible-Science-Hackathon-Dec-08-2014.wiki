- [Using RStudio on Docker](https://github.com/rocker-org/rocker/wiki/Using-the-RStudio-image)

- [R on Docker](https://github.com/rocker-org/rocker/wiki)

# Running on OSX

```
boot2docker up
$(boot2docker shellinit)
docker run -d -p 8787:8787 rocker/hadleyverse
```