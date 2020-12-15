# Application Providers

ServerHD collects data from a variety of sources to provide *applications*. An application has the following content:
 - Name
 - URL
 - Icon
Not all provides offer complete applications, so sometimes data is not usable or defaults have to be used. A combination of multiple application provides can be used to try and build a complete app definition.

## Providers

- [Docker Unix Socket](#Docker-Socket)
- [Træfik v2 API](#Traefik-v2-API)
- [Static File](#Static-File)

### Docker Socket

The Docker Unix Socket can be used to provide app names based on running container names. By default, all running containers will be converted to apps where the name is the exact same as the running container name, the icon and URL will not be completed. However, using docker's label system, if a container is created with labels, both the icon name and url can be provided. For example, if the labels `shd.icon=docker` and `shd.url=https://docker.io` are given to a container named `example`, the complete app can then be provided via ServerHD.

The labels system here can also be used to hide containers from ServerHD. Adding the label `shd.hidden=true` to a container will force ServerHD to pass when converting the data to an 'application'.

### Traefik v2 API

### Static File