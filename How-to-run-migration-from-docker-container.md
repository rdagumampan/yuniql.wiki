Run your database migration thru a docker container. This is specially helpful on linux environments and CI/CD pipelines as it facilitates your migration without having to worry any local installations or runtime dependencies. 

Assuming you have a local structure in place and a docker service running. To initiate such structure, call `yuniql init`.

```bash
yuniql-nightly> yuniql init
yuniql-nightly> dir /O:N

10/21/2019  22:41    <DIR>          _draft
10/21/2019  22:41    <DIR>          _init
10/21/2019  22:41    <DIR>          _post
10/21/2019  22:41    <DIR>          _pre
10/21/2019  22:41    <DIR>          v0.00
10/21/2019  22:41                   Dockerfile
10/21/2019  22:41                   README.md
10/21/2019  22:41                   .gitignore
```

```bash
docker build -t <your-project-name> .
docker run <your-project-name> -c "your-connection-string"
docker logs <container-id> -f
```

#### How does this works?
When you call `docker build`, we pull the base image containing the nightly build of `yuniql` and all of your local structure is copied into the image. When you call `docker run`, `yuniql run` is executed internally on your migration directory.

>NOTE: The container must have access to the target database. You may need to configure a firewall rule to accept login requests from the container hosts esp for cloud-based databases.

#### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).