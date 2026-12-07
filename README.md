# ssdd.replicated-web-app

A fault tolerance minimal web-app based on docker-compose and nginx

A hands-on example of **replication**, for *Sistemas Distribuidos* (SSDD, UCLM).

Replicating a service means running several copies of it so that the system as a whole is better than any single copy: more throughput, and above all more availability. This repository builds the simplest possible case — identical copies of a **stateless** web server behind a single entry point — so that

* requests are **spread over the replicas** (load balancing), and
* the service **survives the failure of a replica** (fault tolerance),

all of it without the client noticing that there is more than one server.

Replication is easy here because the replicas share no state: any copy can answer any request, so there is nothing to keep in sync. The hard part of replication — consistency models, quorums, atomic commitment — appears the moment replicas hold data that changes. Everything below can be built and broken in a few minutes, and the final sections point at exactly where this simple design stops working.

## Architecture

<img src="docs/architecture.png" width="540" alt="Architecture: NGINX in front of two replicated Flask instances, all running as Docker containers">

Three containers, orchestrated by Docker Compose:

| Container | Role | Reachable at |
|---|---|---|
| `nginx` | reverse proxy / load balancer | `localhost:8081` (published) |
| `flask_app-app-1` | replica 1 of the web app | `app:5000` (internal only) |
| `flask_app-app-2` | replica 2 of the web app | `app:5000` (internal only) |

The replicas are **not** published to the host. The only way in is NGINX, which forwards every request to one of the replicas. Because the service is **stateless** (it just answers `/ping`), any replica can answer any request and no consistency protocol is needed between them.

Each replica reports its own container ID in the response body, which is the only way the client can tell which one served the request:

```python
@app.route('/ping')
def ping():
    return 'PONG UCLM (from {})'.format(socket.getfqdn()), 200
```

> **This deliberately breaks transparency.** A replicated service is supposed to be *replication transparent*: the client sees one single logical service and cannot tell how many copies implement it, or which one answered. Leaking `socket.getfqdn()` into the response body destroys exactly that property. It is done here on purpose, and only for didactic reasons: without it, every answer would be byte-for-byte identical and there would be no way to observe the load balancing or the failover you are about to produce. Keep in mind that this line is the instrument, not the service — a real deployment would never expose its internal topology to clients, both because transparency is the whole point and because it hands an attacker a free map of the back end.

## Project layout

```console
~/flask_app$ tree
.
├── app
│   ├── app.py            # the replicated service (Flask)
│   ├── Dockerfile        # image of a replica
│   └── requirements.txt
├── docker-compose.yml    # the 2 services: app (scalable) + nginx
├── Makefile              # shortcuts: make run / open / logs / down
└── nginx
    ├── Dockerfile        # image of the load balancer
    └── nginx.conf        # the upstream + proxy_pass
```

## Quick start

```console
~/flask_app$ make run        # docker compose up --build -d --scale app=2
~/flask_app$ make open       # xdg-open http://localhost:8081/ping
~/flask_app$ make down       # stop and remove everything
```

Requirements: Docker Engine with the Compose v2 plugin (`docker compose`). Nothing is installed on the host: Python, Flask and NGINX all live inside the images.

> **Give it a few seconds.** `depends_on` only waits for the replica *containers* to start, not for Flask to be *listening*, so a request fired immediately after `make run` can still get a `502 Bad Gateway`. Worse, that early failure makes NGINX quarantine the replica it hit for `fail_timeout` (10 s), so the first answers may all come from the same container. Wait ~10 s and the balancing becomes even. Distinguishing *"starting"* from *"failed"* needs health checks — see the exercises.

---

## Step by step

### Step 1: the Flask web app

[`app/app.py`](flask_app/app/app.py) is a 10-line service with a single endpoint, and [`app/requirements.txt`](flask_app/app/requirements.txt) contains just `flask`. You can run it bare, without any container:

```console
~/flask_app/app$ pip3 install -r requirements.txt
~/flask_app/app$ python3 app.py
 * Running on http://0.0.0.0:5000 (Press CTRL+C to quit)
~/flask_app/app$ curl http://localhost:5000/ping
PONG UCLM (from myhost)
```

`app.run('0.0.0.0', ...)` (not `127.0.0.1`) is what later makes the server reachable from *outside* its container.

### Step 2: dockerizing the web server

[`app/Dockerfile`](flask_app/app/Dockerfile) packs the service into an image. `requirements.txt` is copied and installed *before* the rest of the code, so that editing `app.py` does not invalidate the cached `pip install` layer:

```dockerfile
FROM python:alpine
EXPOSE 5000
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD python app.py
```

One image, many replicas: every replica is a container started from this *same* image. This is what makes them interchangeable.

### Step 3: the NGINX load balancer

[`nginx/nginx.conf`](flask_app/nginx/nginx.conf) declares an `upstream` group and forwards everything to it:

```nginx
events {}
http {
    upstream replicated_app {
        server app:5000;
    }

    server {
        listen 80;
        server_name _;
        location / {
            proxy_pass http://replicated_app;
        }
    }
}
```

Three lines of configuration, and two different name spaces in them — telling them apart is the whole trick:

* **`app`** is **not** a host name: it is the name of the Compose *service*. Docker's embedded DNS resolves it to the IP addresses of **all** the containers of that service, and NGINX turns each resolved address into one peer of the group. That is why a single `server` line covers any number of replicas, and why nothing here has to be rewritten when you scale.
* **`replicated_app`** is a label internal to this file, and you may call it whatever you like. `proxy_pass http://replicated_app` is a reference to the `upstream` block above, *not* a DNS lookup: NGINX looks for a group with that name first, and only falls back to resolving it as a host name if it finds none. (Beware of configurations where both names coincide: then it is impossible to see which of the two mechanisms is at work.)

Within the group, NGINX distributes requests in **round-robin** by default.

[`nginx/Dockerfile`](flask_app/nginx/Dockerfile) just replaces the stock configuration with ours:

```dockerfile
FROM nginx
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/nginx.conf
```

### Step 4: Docker Compose

[`docker-compose.yml`](flask_app/docker-compose.yml) ties it together:

```yaml
name: flask_app
services:
  app:
    build: app

  nginx:
    container_name: nginx
    build: nginx
    ports:
    - 8081:80
    depends_on:
    - app
```

Note that `app` declares **no** `container_name` and **no** `ports`: that is precisely what allows it to be scaled (a fixed name or a fixed host port could only be taken by one container). `nginx` is the only service publishing a port, `8081` on the host, and `depends_on` makes it start last.

The top-level `name` fixes the *project* name, from which Compose derives the name of every container (`flask_app-app-1`), image and network. Without it the project is named after the directory you happen to be in, so cloning the repository into a different folder would silently rename everything and every `docker` command in this document would stop matching.

`--scale app=2` asks for two replicas of `app`:

```console
~/flask_app$ docker compose up --build --detach --scale app=2
 Image flask_app-app Built
 Image flask_app-nginx Built
 Network flask_app_default Created
 Container flask_app-app-1 Started
 Container flask_app-app-2 Started
 Container nginx Started

~/flask_app$ docker compose ps
NAME                   IMAGE                  SERVICE   STATUS         PORTS
flask_app-app-1   flask_app-app     app       Up 4 seconds   5000/tcp
flask_app-app-2   flask_app-app     app       Up 3 seconds   5000/tcp
nginx                  flask_app-nginx   nginx     Up 3 seconds   0.0.0.0:8081->80/tcp

~/flask_app$ docker ps --format '{{.Names}}'
nginx
flask_app-app-1
flask_app-app-2
```

You can watch Docker's embedded DNS (`127.0.0.11`, present in every container) doing the work described in step 3. Ask it for `app` from inside any container of the project, a few times in a row:

```console
~/flask_app$ docker compose exec app nslookup -type=a app.
Server:		127.0.0.11
Address:	127.0.0.11:53

Non-authoritative answer:
Name:	app
Address: 172.18.0.3
Name:	app
Address: 172.18.0.2

~/flask_app$ docker compose exec app nslookup -type=a app.
...
Name:	app
Address: 172.18.0.2
Name:	app
Address: 172.18.0.3
```

One name, one address per replica, and the order changes between queries (DNS round-robin). The trailing dot in `app.` makes the name absolute; without it `nslookup` may append the host's search domain (e.g. `app.uclm.es`) and answer `NXDOMAIN`. The `nginx` image has no `nslookup`, but `docker compose exec nginx getent ahostsv4 app` shows the same list from the load balancer's point of view.

Try `--scale app=5` and run `docker compose ps` again: five replicas, and neither `nginx.conf` nor `docker-compose.yml` has to be touched. There is a catch, though — one worth checking by hand:

```console
~/flask_app$ docker compose up --build --detach --scale app=5
 Container flask_app-app-3 Started
 Container flask_app-app-4 Started
 Container flask_app-app-5 Started

~/flask_app$ for i in $(seq 15); do curl -s localhost:8081/ping; echo; done | sort | uniq -c
      8 PONG UCLM (from d77609b6dc26)
      7 PONG UCLM (from 7e729f32516f)

~/flask_app$ docker compose restart nginx
 Container nginx Started

~/flask_app$ for i in $(seq 15); do curl -s localhost:8081/ping; echo; done | sort | uniq -c
      3 PONG UCLM (from 6017e0fd87dd)
      3 PONG UCLM (from 7e729f32516f)
      3 PONG UCLM (from 953574bc9283)
      3 PONG UCLM (from d77609b6dc26)
      3 PONG UCLM (from f15dd672461c)
```

The three new replicas are running, yet the first 15 requests still go to the original two: NGINX resolved `app` **once**, when it loaded its configuration, and caches that list. Only after reloading it does the group grow to five, perfectly balanced (3 × 5 = 15). Elastic scaling therefore needs either a reload hook or a load balancer that re-resolves DNS at run time (`resolver` + a variable in `proxy_pass`, Traefik, Consul…).

### Step 5: testing the replication

Open <http://localhost:8081/ping> and **press F5 several times**. The container ID in the answer keeps changing, because each reload is served by a different replica:

<img src="docs/browser-reloads.png" width="540" alt="Six consecutive reloads of localhost:8081/ping, alternating between two container IDs">

The same thing from the command line:

```console
~/flask_app$ for i in $(seq 6); do curl -s localhost:8081/ping; echo; done
PONG UCLM (from d77609b6dc26)
PONG UCLM (from 7e729f32516f)
PONG UCLM (from d77609b6dc26)
PONG UCLM (from 7e729f32516f)
PONG UCLM (from d77609b6dc26)
PONG UCLM (from 7e729f32516f)
```

And from the replicas' own logs, where each one only sees *its* share of the requests — all of them coming from `172.18.0.4`, the NGINX container, never from the real client:

```console
$ docker logs flask_app-app-1 -f
172.18.0.4 - - [01/Dec/2026 13:41:11] "GET /ping HTTP/1.1" 200 -
172.18.0.4 - - [01/Dec/2026 13:41:11] "GET /ping HTTP/1.1" 200 -
172.18.0.4 - - [01/Dec/2026 13:41:11] "GET /ping HTTP/1.1" 200 -
```

```console
$ docker logs flask_app-app-2 -f
172.18.0.4 - - [01/Dec/2026 13:41:11] "GET /ping HTTP/1.1" 200 -
172.18.0.4 - - [01/Dec/2026 13:41:11] "GET /ping HTTP/1.1" 200 -
172.18.0.4 - - [01/Dec/2026 13:41:11] "GET /ping HTTP/1.1" 200 -
```

### Step 6: fault tolerance

Load balancing is only half of the story. Kill one replica and the service keeps answering — with a degraded capacity, but without an outage:

```console
~/flask_app$ docker stop flask_app-app-2
flask_app-app-2

~/flask_app$ for i in $(seq 4); do curl -s localhost:8081/ping; echo; done
PONG UCLM (from 7e729f32516f)
PONG UCLM (from 7e729f32516f)
PONG UCLM (from 7e729f32516f)
PONG UCLM (from 7e729f32516f)
```

NGINX notices the failure on its own (`max_fails=1`, `fail_timeout=10s` by default) and takes the dead peer out of rotation, leaving a trace in its error log:

```console
~/flask_app$ docker logs nginx 2>&1 | grep error
[error] 20#20: *13 upstream timed out (110: Connection timed out) while connecting
to upstream, client: 172.18.0.1, server: _, request: "GET /ping HTTP/1.1",
upstream: "http://172.18.0.3:5000/ping", host: "localhost:8081"
```

Bring the replica back and, once `fail_timeout` has elapsed, NGINX retries it and it rejoins the rotation by itself:

```console
~/flask_app$ docker start flask_app-app-2
flask_app-app-2

~/flask_app$ for i in $(seq 6); do curl -s localhost:8081/ping; echo; done   # ~10 s later
PONG UCLM (from 7e729f32516f)
PONG UCLM (from 7e729f32516f)
PONG UCLM (from d77609b6dc26)
PONG UCLM (from 7e729f32516f)
PONG UCLM (from d77609b6dc26)
PONG UCLM (from 7e729f32516f)
```

Note that the very first request after the crash is *not* free: it pays the detection cost (a connection timeout) before being retried on the healthy replica. Replication hides failures, it does not make them invisible.

When you are done:

```console
~/flask_app$ make down
```

---

## Things worth discussing in class

* **Stateless by design.** Replication is trivial here *only* because replicas share no state. Add a counter, a session or a database and you are immediately back to consistency models, quorums and atomic commitment.
* **Transparency vs. observability.** The container ID in the response body is a hole punched in the replication transparency on purpose, so that you can *see* the mechanism. How would you observe the same behaviour without that hole, the way you would have to in production? (Replica logs, as in step 5; NGINX access logs with `$upstream_addr`; metrics or distributed tracing — all of them on the server side, where the client cannot reach.)
* **Who detects the failure?** Nobody votes and nobody elects a leader: detection is local to NGINX and based on timeouts, i.e. an *unreliable failure detector*. A replica that is merely slow is indistinguishable from a dead one.
* **The proxy is a single point of failure.** Two app replicas, one NGINX. Making *it* fault tolerant (`keepalived`, a virtual IP, DNS round-robin…) is a different and harder problem.
* **Service discovery.** `server app:5000` works because Docker's DNS keeps the replica list up to date. NGINX, however, resolves the upstream names when the configuration is loaded, so replicas created *after* NGINX started are not picked up until it reloads.

### Exercises

1. Scale to 5 replicas (remember to reload NGINX) and check how fair the distribution really is: `docker compose logs app | grep GET | cut -d'|' -f1 | sort | uniq -c`.
2. Change the balancing policy to `least_conn` or `ip_hash` and explain when each one makes sense (hint: `ip_hash` gives you sticky sessions, at the cost of an uneven load).
3. Add an artificial delay to `/ping` and measure how long a crashed replica keeps hurting latency. Then tune `max_fails` / `fail_timeout`.
4. Add a `/counter` endpoint that increments a global variable and reload a few times. Explain the result in terms of consistency models: what does a client observe, and which guarantee is being violated?
5. Give `app` a `healthcheck` and make `nginx` wait with `depends_on: {app: {condition: service_healthy}}`, so that the cold-start `502` of the quick start disappears. Why can no amount of waiting remove the problem in the general case?

## Notes

* The Flask development server is used on purpose, for clarity. It is single-threaded and not meant for production; a real deployment would use `gunicorn` or `uwsgi` behind NGINX.
* Container names follow the Compose **v2** convention (`flask_app-app-1`, with dashes). The older v1 tool (`docker-compose`, now EOL) named them `flask_app_app_1`, which is why hard-coding replica host names in `nginx.conf` is a bad idea — the service name `app` is stable.

## Source

Adapted from the article published in [medium.com](https://medium.com) by *@itaymelamed*, for the Replication topic of **Sistemas Distribuidos** (SSDD), Escuela Superior de Informática, UCLM.
