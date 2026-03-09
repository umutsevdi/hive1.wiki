# Hive1 Wiki

The Hive is an open source community platform.

## Building From Source

Use provided docker-compose file to launch the application.

```sh
docker-comopose up
```


## Deployment

Deployment requires Dockerhub credentials and can be only done by merging 
to the master branch.

- [Front-end](./apps)
    `docker build -f apps/Dockerfile -t sevdiumut/hive-web:latest --build-arg  VITE_API={YOUR_ENDPOINT} .`
- [Back-end](./backend)
    `docker build -f backend/Hive1/Dockerfile -t sevdiumut/hive:latest .`


> [!TIP]
> Useful links:
> - [Back-end](https://github.com/umutsevdi/hive1/tree/master/backend/Hive1)
> - [Front-end](https://github.com/umutsevdi/hive1/tree/master/apps)
> - [Project Page](https://github.com/users/umutsevdi/projects/3)
