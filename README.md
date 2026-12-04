# create-user

> **No longer maintained.** Creating a user with given ids is a single command in the Dockerfile, with no extra image:
> ```dockerfile
> ARG APP_USER_ID=1000
> ARG APP_GROUP_ID=1000
> # Debian/Ubuntu: re-number an existing user...
> RUN groupmod -g ${APP_GROUP_ID} www-data && usermod -u ${APP_USER_ID} -g ${APP_GROUP_ID} www-data
> # ...or create a new one (Alpine)
> RUN addgroup -g ${APP_GROUP_ID} appuser && adduser -u ${APP_USER_ID} -G appuser -D appuser
> ```
> The Docker image stays available on Docker Hub for existing builds.

Shell script to create or update user, copied from [this](https://github.com/paslandau/docker-php-tutorial/blob/part_3_structuring-the-docker-setup-for-php-projects/.docker/.shared/scripts/create_user.sh) docker tutorial initially.
[Docker image](https://hub.docker.com/repository/docker/tkotosz/create-user) is also available.

## Usage

```
FROM debian

# Install create-user script
COPY --from=tkotosz/create-user /usr/bin/create-user /usr/local/bin/create-user

# Create www-data user
ARG APP_USER=www-data
ARG APP_GROUP=www-data
ARG APP_USER_ID=1000
ARG APP_GROUP_ID=1000
RUN create-user ${APP_USER} ${APP_GROUP} ${APP_USER_ID} ${APP_GROUP_ID}

# other stuff...
...
```

See `Dockerfile` in the `test` folder for example.
