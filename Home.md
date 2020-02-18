Something like this:

    git checkout mmed-aptible
    docker build -t "mmed:Dockerfile" .
    docker login docker.pkg.github.com --username jacobembree -p [token]
    docker tag mmed:Dockerfile docker.pkg.github.com/stlouisintegration/docker-drupal/mmed:7.3
    docker push docker.pkg.github.com/stlouisintegration/docker-drupal/mmed:7.3

For the dependency of the mymobileerhealthcare module tests follow the instructions in the registry section of the GitLab project.