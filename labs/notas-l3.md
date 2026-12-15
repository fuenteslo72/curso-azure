


az acr repository --help

Commands:
    delete                 : Delete a repository or image in an Azure Container Registry.
    list                   : List repositories in an Azure Container Registry.
    list-deleted [Preview] : List soft-deleted repositories in an Azure Container Registry.
    show                   : Get the attributes of a repository or image in an Azure Container
                             Registry.
    show-tags              : Show tags for a repository in an Azure Container Registry.
    untag                  : Untag an image in an Azure Container Registry.
    update                 : Update the attributes of a repository or image in an Azure Container
                             Registry.

docker history $LOGIN/$ALUMNO/api:v2

<missing>      23 hours ago   WORKDIR /app                                    8.19kB    buildkit.dockerfile.v0
<missing>      5 days ago     CMD ["node"]                                    0B        buildkit.dockerfile.v0
<missing>      5 days ago     ENTRYPOINT ["docker-entrypoint.sh"]             0B        buildkit.dockerfile.v0
<missing>      5 days ago     COPY docker-entrypoint.sh /usr/local/bin/ # …   20.5kB    buildkit.dockerfile.v0
<missing>      5 days ago     RUN /bin/sh -c apk add --no-cache --virtual …   5.48MB    buildkit.dockerfile.v0
<missing>      5 days ago     ENV YARN_VERSION=1.22.22                        0B        buildkit.dockerfile.v0
<missing>      5 days ago     RUN /bin/sh -c addgroup -g 1000 node     && …   167MB     buildkit.dockerfile.v0
<missing>      5 days ago     ENV NODE_VERSION=24.24.0                        0B        buildkit.dockerfile.v0
<missing>      11 days ago    CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      11 days ago    ADD alpine-minirootfs-3.25.0-x86_64.tar.gz /…   9.12MB    buildkit.dockerfile.v0

az acr repository show -n $ACR --repository $ALUMNO/api -o jsonc

{
  "changeableAttributes": {
    "deleteEnabled": true,
    "listEnabled": true,
    "readEnabled": true,
    "writeEnabled": true
  },
  "createdTime": "2026-12-15T15:56:16.6488525Z",
  "imageName": "alumno10/api",
  "lastUpdateTime": "2026-12-15T16:01:03.7818517Z",
  "manifestCount": 6,
  "registry": "acrcursoazure7413.azurecr.io",
  "tagCount": 3
}