Something like this:

    git checkout mmed-aptible
    cd 7/apache
    docker build -t docker.pkg.github.com/stlouisintegration/docker-drupal/mmed:7
    docker login docker.pkg.github.com --username jacobembree -p [token]
    docker tag [IMAGE_ID] docker.pkg.github.com/stlouisintegration/docker-drupal/mmed:7.3
    docker push docker.pkg.github.com/stlouisintegration/docker-drupal/mmed:7.3

For the dependency of the mymobileerhealthcare module tests follow the instructions in the registry section of the GitLab project.