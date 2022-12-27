## With Docker Compose

```bash
$ git clone https://github.com/ninoseki/mihama
$ cd mihama

$ cp .env.sample .env

# change REDIS_PORT, REDIS_INSIGHT_PORT and PORT if you want
$ vim .env

$ docker compose up -d
# then the app app will be available on localhost:{PORT}
```