## With Docker Compose

```bash
$ git clone https://github.com/ninoseki/mihama
$ cd mihama

$ cp .env.sample .env
$ cat .env
REDIS_PORT=6379
PORT=8000

# change REDIS_PORT, PORT if you want
$ vim .env

$ docker compose up -d
# then the app app will be available on localhost:{PORT}
```