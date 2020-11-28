The primary notes on development of Ebirah is included in the README. This page contains notes on tips and tricks for developing on Ebirah. I mostly write these for myself, since I cannot always remember all the small things.

# Debugging the Docker image

```bash
$ docker run -it --entrypoint /bin/bash ebirah:latest
```

This was lifted from [my TIL: "Use shell to inspect filesystem of layer"](http://jonasbn.github.io/til/docker/use_shell_for_layer.html)

# Pushing the Docker image to DockerHub

```bash
# login
$ cat DOCKERHUB_ACCESS_TOKEN | docker login -u jonasbn --password-stdin

# Tag 
$ docker tag jonasbn/ebirah:TAGNAME

# Push
$ docker push jonasbn/ebirah:TAGNAME
```

`Latest` is always build automatically from master. Remember to logout between switching repositories.

# Pushing the Docker image to GitHub Container Repository

This is currently being attempted automated using GitHub Actions, please see: `.github/workflows/docker-publish.yml`. Perhaps automation can be extended to cover both repositories.

```bash
# login
# REF: https://docs.github.com/en/free-pro-team@latest/packages/getting-started-with-github-container-registry/migrating-to-github-container-registry-for-docker-images
$ cat GITHUB_ACCESS_TOKEN | docker login ghcr.io -u jonasbn --password-stdin

# Tag 
$ docker tag ghcr.io/jonasbn/ebirah:TAGNAME

# Push
$ docker push ghcr.io/jonasbn/ebirah:TAGNAME
```

Remember to logout between switching repositories.