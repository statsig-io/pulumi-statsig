FROM jetpackio/devbox:0.23.2@sha256:58a05ed484c7450ec123de6096e929e08d28cff51d75db4d8ba9e68078fc303e

# Installing your devbox project
WORKDIR /code
COPY devbox.json devbox.json
COPY devbox.lock devbox.lock
RUN sudo chown -R "${DEVBOX_USER}:${DEVBOX_USER}" /code


RUN devbox run -- echo "Installed Packages."

RUN devbox shellenv --init-hook >> ~/.profile
