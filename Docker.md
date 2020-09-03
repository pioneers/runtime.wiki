# Docker

This wiki will not cover how to use Docker. For that, instead read `docker/README.md`. Instead, it will cover a brief description of Docker as well as why we use it.

## Terminology

A Docker **container** can be thought of as a lightweight VM that encapsulates your dependencies and your code. It is essentially shielded from the rest of your computer and even allows it to emulate other OSes. 

A Docker **image** is a compressed object holding all the dependencies that you specify. A Docker image runs inside a Docker container.

A **Dockerfile** is how you specify the dependencies in your image. It uses a simplified command structure (see https://docs.docker.com/engine/reference/builder/) which allows you to run any bash command. The nice thing about a Docker image is that it caches the image between every `RUN`, `ADD` or `COPY` command. This allows you to build images quickly after you've built it the first time. 

## Use Case

We use Docker because we want a development environment that is 1. As similar to the Raspberry Pi as possible and 2. As consistent among developers as possible. Having a Docker image used by all members allows us to do that. Additionally, it also handles any dependency issues so developers don't need to install our dependencies themselves. Instead, they can just download the image and immediately start running/developing Runtime. 

## Base Image

If you look into the `docker` folder, you will see we have one Dockerfile that just copies files and another base Dockerfile that installs all dependencies. The reason we use this base Docker image is that we want to reduce the time for building an image as much as possible. At this point, the dependencies used in this project will likely not change and so we can keep the dependencies in one image that we rarely update. The actual image will then just build on top of the base image using the `FROM` Dockerfile command, so the only steps when building are to add the new source files and do `runtime build`. Since the dependencies are already installed when you download the base image, the building of the image takes 1 minute instead of 1 hour.

