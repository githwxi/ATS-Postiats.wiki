Our project now supports automatic docker image deployment through continuous integration. This wiki page will give a brief description for all contributors and maintainers of the project. 

## The Big Picture

All development happens in [githwxi/ATS-Postiats](https://github.com/githwxi/ATS-Postiats/), but the released docker image is built from [ats-lang/ATS-Postiats-release](https://github.com/ats-lang/ATS-Postiats-release/), which is a repo dedicated for release, and it closely tracks the latest source from the dev repo. 

From this point on, all the source files for continuous integration will refer to the release repo. And currently, those files are under the `my-travis-ci` folder, accessible from [here](https://github.com/ats-lang/ATS-Postiats-release/tree/master/my-travis-ci).

The continuous integration script does the following things as indicated in `travis.yml` file. 

1. Prepare: install dependencies, install ATS1
2. Testing: compile ATS2, run regression test
3. Post-Testing: build docker image and push to docker hub, build ATS2 books and tutorials

Such process is triggered on every commit or pull request, and can be tracked at <https://travis-ci.org/ats-lang/ATS-Postiats-release>. The process will be repeated in all four combinations of OS (`linux`, `macosx`) and compilers (`gcc`, `clang`) except that the docker image will only be built in `linux`/`gcc` combination.

## Docker Image

The docker image is hosted at <https://hub.docker.com/r/steinwaywhw/ats/tags/>, where `steinwaywhw/ats:git` is the latest dev image. You can do 

    docker pull steinwaywhw/ats:git

to get this image. You can use, for example,
 
    docker run --volume=$(PWD):/tmp --rm -it steinwaywhw/ats:git bash

to enter the image and mount the current directory on the host machine into `/tmp` inside the docker.

## Building Docker Image

The image is built on top of a base image to save time. Otherwise, TravisCI will kill the process for running overtime. The base image is hosted at <https://github.com/steinwaywhw/docker-ats-base/>, and is published as `steinwaywhw/ats-base` on [docker hub](https://hub.docker.com/r/steinwaywhw/ats-base/). The base image contains all library dependencies (`libgmp`, `libjson`, etc.) and target language runtimes (`erlang`, `python`, `nodejs`, etc.) and tools (`z3`). You can check the git repo for details. 

On top of this base image, our scripts (`build_docker.sh`, `Dockerfile`) will actually build the image from the source during continuous integration. One can take a look at these files, whose names are self-explanatory. One thing to note is that we are re-using the same set of scripts for both testings in TravisCI, and for building Docker images. Namely, if the TravisCI tests passed, the image should also be successfully built. These files are, 

* `install_ats1.sh`, install ATS1
* `install_osx.sh`, install dependencies when testing under `macosx`
* `install_ats2.sh`, compile and install ATS2
* `install_contrib.sh`, compile and install contributed libraries
* `install_utilities.sh`, compile and install some ATS2 tools
* `test_regress.sh`, run regression tests
* `build_docker.sh`, build and push the image
* `Dockerfile`, the spec for building Docker image

The `build_docker.sh` is in charge of building and pushing the image. The login for docker hub is handled in `travis.yml` by calling `docker login`, with a username and a password. This info is encrypted as a `secure` item under the `env` section in `travis.yml`. To encrypt, please refer to <https://docs.travis-ci.com/user/environment-variables/#Encrypting-environment-variables>. Such encryption is repo _dependent_. Many failed builds are related to wrong encryption and login failure caused by that.

* If we are on the master branch, and we have a tag, we will tag the image as `steinwaywhw/ats:some_version` and `steinwaywhw/ats:latest` since this is a formal release.
* If we are on the master branch, but this commit does not contain a tag, we will tag the image as `steinwaywhw/ats:git` since this is not a release version, but just a new commit in the git repo. 
* If we are not on the master branch, we will tag the image as `steinwaywhw/ats:some_branch`.

After building the image, `docker push` will be called to push the image to Docker hub. 