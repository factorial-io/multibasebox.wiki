In the docker submodule there is a build file
https://github.com/stmh/drupal-docker/blob/master/docker/Dockerfile
if that file is build once it will re-build similar docker instances from cache

So before doing,
    $ fab config:mbb docker:run
for the first time, make sure you have latest version of docker submodule.