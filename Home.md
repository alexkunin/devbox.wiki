https://registry.hub.docker.com/u/alexkunin/devbox/

    docker start -ai devbox || \
        docker run \
            -it \
            --name devbox \
            --hostname devbox \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v /c/Users/Alex/Documents/Projects:/shared \
            -v $SSH_AUTH_SOCK:$SSH_AUTH_SOCK \
            -e SSH_AUTH_SOCK=$SSH_AUTH_SOCK \
            alexkunin/devbox