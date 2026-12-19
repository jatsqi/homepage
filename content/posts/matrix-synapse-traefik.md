+++
date = '2026-11-20T19:18:46Z'
draft = false
title = 'Self-Hosting a Matrix Homeserver with Synapse, LiveKit Voice Channels and Traefik'
author = 'Johannes Quast'
+++

There are a lot of guides about self-hosting your own Matrix Homeserver of your choice with Docker, such as Synapse, Tuwunel and so on.
Unfortunately, for people like me with an existing HomeLab, there seems to be no guide which explains _end-to-end_ how to get to a setup which also supports voice channels and how to expose everything to the internet so me and my friends can have fun. I mean, don't get me wrong, all of this information is available _somewhere_, but I found this a rather tedious process to piece together all the components I need, so let's change that.

At the end of this guide, we will have a Docker setup

* ... that includes Synapse as our Homeserver. I mainly chose Synapse as it's the current "reference implementation" and I very much prefer stability over feature richness. Users will have Matrix IDs like `@user-id:yourdomain.tld`.
* ... that supports voice channels via a separate LiveKit server.
* **(optional)** ... that uses Traefik as a reverse proxy to expose everything to the Internet, so my friends don't need a VPN to interact with the services. For the RTC part in particular that's something I've not found for Traefik in the official documentation. However, there are guides available for [Nginx, Caddy and HAProxy](https://github.com/element-hq/element-call/blob/main/docs/self_hosting.md) if you want to use a different reverse proxy.

## Prerequisites

We need:

* A server with [Docker](https://docs.docker.com/engine/install/) installed.
* For the Traefik section: an existing Traefik instance with the file provider, an HTTPS entry point and valid certificates. Traefik must be able to reach the Docker host.
* A public IP address and a domain `yourdomain.tld`.
  * For the (sub-)domains `yourdomain.tld`, `matrix.yourdomain.tld`, `matrix-rtc.yourdomain.tld` you have to set up A records pointing to the public IP address.
  * Technically, we don't need the `matrix.yourdomain.tld` subdomain, but we will set it up anyway in case the root domain will be used for serving other things (like a website, ...). Thus, we will delegate all the Matrix homeserver traffic to `matrix.yourdomain.tld` later.
* A bit of patience...

## Setting up the Homeserver itself

Let's start with the easy part, as there is a lot of documentation available on how to do that.
First, we have to create a few files:

* Files needed for Synapse to function properly.
* A `docker-compose.yml`, which contains the definitions for all of our services.
* A `.env`, for passwords and such.

Do not start the containers yet!

```yaml
services:

  synapse:
    image: docker.io/matrixdotorg/synapse:latest
    restart: unless-stopped
    environment:
      - SYNAPSE_CONFIG_PATH=/data/homeserver.yaml
    volumes:
      - ./synapse-data:/data
    depends_on:
      - db
    ports:
      - 8008:8008/tcp

  db:
    container_name: synapse_db
    hostname: synapse_db
    image: docker.io/postgres:14-alpine
    environment:
      - POSTGRES_USER=synapse
      # Change the password in the .env file!
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_INITDB_ARGS=--encoding=UTF-8 --lc-collate=C --lc-ctype=C
    volumes:
      - ./synapse-db/schemas:/var/lib/postgresql/data
```

The corresponding `.env` file, which you can also just inline, should look like this:

```
POSTGRES_PASSWORD=<my super cool password>
```

There are a few things going on here, so let's discuss them:

* The compose file consists of two services at the moment: the Synapse server and its database.
* The data will be stored in two local folders, namely `synapse-db` and `synapse-data` for the database and configuration files respectively. You can also use named Docker volumes here, but let's keep things simple and just use local folders.
* We map port `8008`, so that the reverse proxy we set up later can reach the server. Note that we never expose this port to the internet directly. Docker publishes these ports on all host interfaces by default, so be careful when the server is already exposed to the internet.
* The `.env` file contains our passwords.

Next, we can continue with the configuration for Synapse. First, we need to generate a signing key and a default configuration file for Synapse.

```shell
docker run -it --rm --volume "$(pwd)/synapse-data:/data" -e SYNAPSE_SERVER_NAME=yourdomain.tld -e SYNAPSE_REPORT_STATS=no matrixdotorg/synapse:latest generate
```

This will spin up a Synapse docker container and run the `generate` command, which generates a local `synapse-data` folder containing three files.
The domain is supplied through `SYNAPSE_SERVER_NAME` and will later be part of your users' Matrix IDs.
Afterwards, the file structure should look like this:

```
synapse-data/
├─ homeserver.yaml
├─ <domain.tld>.signing.key
├─ <domain.tld>.log.config
docker-compose.yml
```

We are only interested in the `homeserver.yaml`, for now, so let's open it and see what's inside! Keep the generated secrets rather than replacing them with the placeholders below.

```yaml
server_name: "yourdomain.tld"
pid_file: /data/homeserver.pid

listeners:
  - port: 8008
    resources:
    - compress: false
      names:
      - client
      - federation
    tls: false
    type: http
    x_forwarded: true

database:
  name: sqlite3
  args:
    database: /data/homeserver.db

log_config: "/data/yourdomain.tld.log.config"
media_store_path: /data/media_store
registration_shared_secret: "<secret>"
report_stats: true
macaroon_secret_key: "<secret>"
form_secret: "<secret>"
signing_key_path: "/data/yourdomain.tld.signing.key"
trusted_key_servers:
  - server_name: "matrix.org"
```

That's a fairly small configuration file for such a service. Indeed, there are a [lot more options](https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html) you can configure, but let's keep things simple for now.
One thing we have to edit is the `database` section, as we are **not** using SQLite, but the shiny PostgreSQL database we added to the compose file earlier.

```yaml
database:
  # Name of the python database driver.
  name: psycopg2
  txn_limit: 10000
  args:
    user: synapse
    # Replace the password!
    password: <your password from the .env file>
    database: synapse
    # Name of the database container in the compose file.
    host: synapse_db
    port: 5432
    # "cp" means "connection pool", we just leave it at the default values.
    cp_min: 5
    cp_max: 10
```

And voilà, we have set up ourselves a Homeserver.

### Traffic Delegation

At the beginning I mentioned that there are cases where the root domain itself is already serving something else, e.g. a small blog like this one.
Thus, we would like to delegate all matrix related traffic to a dedicated subdomain, e.g. to `matrix.yourdomain.tld`, which we'll set up next.
For that, we have to somehow tell everyone connecting to our homeserver that even though the user IDs look like `@user-id:yourdomain.tld`, they should please contact `matrix.yourdomain.tld` instead. This can be achieved by serving so-called `.well-known` files, i.e., some files which "point" to the right subdomain:

* `yourdomain.tld/.well-known/matrix/server`, used by **other Matrix servers** (federation peers) to find out where your actual homeserver is when they want to send federated traffic to your domain.
* `yourdomain.tld/.well-known/matrix/client`, used by **Matrix clients** for the same purpose.

As Traefik is only a proxy, we use a webserver like `Nginx` to serve these files.
For that, we simply add a webserver to our existing `docker-compose.yml`.

```yaml
  nginx:
    image: "nginx:latest"
    restart: "always"
    volumes:
      - ./nginx-data/default.conf:/etc/nginx/conf.d/default.conf:ro
    ports:
      - "8080:80"
```

A simple `default.conf` which we put into the `nginx-data` folder could look like this:

```
server {
  listen 80;
  server_name yourdomain.tld;

  location /.well-known/matrix/server {
    access_log off;
    add_header Access-Control-Allow-Origin *;
    default_type application/json;
    return 200 '{"m.server": "matrix.yourdomain.tld:443"}';
  }

  location /.well-known/matrix/client {
    access_log off;
    add_header Access-Control-Allow-Origin *;
    default_type application/json;
    return 200 '{"m.homeserver": {"base_url": "https://matrix.yourdomain.tld"}}';
  }
}
```

With that, our final folder structure should look like this (`synapse-db` is created when PostgreSQL starts):

```
synapse-data/
├─ homeserver.yaml
├─ <domain.tld>.signing.key
├─ <domain.tld>.log.config
synapse-db/
├─ ...
nginx-data/
├─ default.conf
docker-compose.yml
```

And just like that, we have a very simple Synapse set up!

## RTC for voice calls

Next, we want to add support for _voice channels_ using LiveKit.
Instead of letting one big service (e.g. Synapse) handle all of the features, Matrix outsources this part to an SFU (Selective Forwarding Unit), and the de-facto standard for this in the Matrix world is [LiveKit](https://livekit.io/).
I doubt that this changes anytime soon, but nobody knows.
An SFU works a little differently than one might expect: every participant sends their audio and video to the SFU rather than separately to everyone else in the call. You can imagine this like some kind of distributor which forwards the streams on a remote server without mixing them.

Of course, we don't want random people joining our calls, so LiveKit expects its clients to present a valid token.
For LiveKit, we'll need two different services:

1) A service handling authentication via JSON Web Tokens (JWT), namely the `lk-jwt-service` maintained by Element.
2) A service providing the necessary endpoints for talking to each other, namely LiveKit itself.

The standalone OpenID-to-JWT flow below is supported by `lk-jwt-service` `0.10.0`, but deprecated. Later releases require an [application-service integration](https://github.com/element-hq/lk-jwt-service), so be careful when replacing the tag with :latest.

```yaml
  matrix-rtc-jwt:
    image: ghcr.io/element-hq/lk-jwt-service:0.10.0
    container_name: matrix-rtc-jwt
    environment:
      - LIVEKIT_JWT_BIND=:8080
      - LIVEKIT_URL=wss://matrix-rtc.yourdomain.tld
      - LIVEKIT_KEY=<some random key>
      - LIVEKIT_SECRET=<some random secret>
      - LIVEKIT_FULL_ACCESS_HOMESERVERS=yourdomain.tld
    restart: unless-stopped
    ports:
      - "8081:8080"

  matrix-rtc-livekit:
    image: livekit/livekit-server:latest
    container_name: matrix-rtc-livekit
    command: --config /etc/livekit.yaml
    restart: unless-stopped
    volumes:
      - ./rtc-data/livekit.yaml:/etc/livekit.yaml:ro
    ports:
      - "7880:7880/tcp"
      - "7881:7881/tcp"
      - "50100-50200:50100-50200/udp"
```

There are a few things going on here, so let's discuss them one by one:

* The flow when joining a call looks like this: the client first asks **Synapse** for an OpenID token, which is Matrix' way of saying "yes, this user is who they claim to be".
The client then trades this token at the `lk-jwt-service` in exchange for a signed JWT, and finally presents that JWT to the LiveKit server to join the actual room.
So Synapse only vouches for your identity, the whole media stuff happens without it ever seeing a single audio packet.
We have to set a few environment variables to make this work.
* The `LIVEKIT_KEY` and `LIVEKIT_SECRET` pair is used to sign those JWTs.
It has to match the key/secret pair in the LiveKit configuration **exactly**, otherwise the server will reject every single token. Note that we set the environment variables on the JWT service, not the LiveKit service itself!
* `LIVEKIT_URL` is the address which gets handed to the clients alongside the JWT, so they know where to actually connect to.
* `LIVEKIT_FULL_ACCESS_HOMESERVERS` lists the homeservers whose users may create LiveKit rooms. Users from other homeservers can still join existing rooms, so this is **not** a general access whitelist.
* The LiveKit server itself needs surprisingly little: we simply point it at a configuration file which we mount read-only into the container.
* Port `7880` is used for the signaling, `7881` acts as a TCP fallback for clients behind restrictive firewalls, and the UDP range `50100-50200` is used for the audio traffic.

A **key/secret pair** can be generated either using a random generator or by invoking `docker run --rm livekit/livekit-server:latest generate-keys`, which is probably the better way. The output should look like this (**DO NOT USE THESE EXAMPLE KEYS**):

```
$ docker run --rm livekit/livekit-server:latest generate-keys
API Key:  API7oXFaaCcLCLS
API Secret:  gU8OsXRDSPTk9gq2xV1zXE3e2QZHww45OvTODrSKzLI
```

The `livekit.yaml` goes into the `rtc-data` folder and is quite easy to configure as well:

```yaml
port: 7880
bind_addresses:
  - ""
rtc:
  use_external_ip: true
  tcp_port: 7881
  port_range_start: 50100
  port_range_end: 50200
keys:
  <some random key>: <some random secret>
room:
  auto_create: false
```

The `keys` section **must** contain the very same key/secret pair we exported to the JWT service earlier (via environment variables).
`room.auto_create: false` ensures LiveKit does not bypass the JWT service's room-creation restriction. `rtc.use_external_ip` discovers the public IP via STUN, so you don't have to hardcode it.

Clients also need to be able to somehow discover the RTC backend. For this, just add the following settings to `homeserver.yaml` we created earlier:

```yaml
experimental_features:
  msc3266_enabled: true
  msc4143_enabled: true
  msc4222_enabled: true
max_event_delay_duration: 24h
rc_message:
  per_second: 0.5
  burst_count: 30
rc_delayed_event_mgmt:
  per_second: 1
  burst_count: 20
```

With that, our directory structure should look like this:

```
synapse-data/
├─ homeserver.yaml
├─ <domain.tld>.signing.key
├─ <domain.tld>.log.config
synapse-db/
├─ ...
nginx-data/
├─ default.conf
rtc-data/
├─ livekit.yaml
docker-compose.yml
```

## Wiring everything together with Traefik

Now that we have all services set up, let's expose everything to the internet via a reverse proxy. I'm going to use Traefik for this, but there are many options available (such as Caddy, Nginx, HAProxy, ...). I will only cover how to correctly configure routers and services, not the Traefik service itself. The dynamic HTTP config can be found below.
In short, we have to set up various rules to correctly route incoming requests to the correct services. For e.g. the JWT service, we have to do some additional processing to strip away certain path segments that are only used to "choose" the correct service.

```
http:
  routers:
    synapse:
      rule: "Host(`matrix.yourdomain.tld`)"
      entryPoints:
        - <your entry point>
      tls: true
      service: synapse

    well-known:
      rule: "Host(`yourdomain.tld`)"
      entryPoints:
        - <your entry point>
      tls: true
      service: well-known

    rtc-jwt:
      rule: "Host(`matrix-rtc.yourdomain.tld`) && (PathPrefix(`/livekit/jwt/sfu/get`) || Path(`/livekit/jwt/healthz`))"
      entryPoints:
        - <your entry point>
      tls: true
      service: rtc-jwt
      middlewares:
        - rtc-jwt-strip

    rtc-sfu:
      rule: "Host(`matrix-rtc.yourdomain.tld`) && !(PathPrefix(`/livekit/jwt/sfu/get`) || Path(`/livekit/jwt/healthz`))"
      entryPoints:
        - <your entry point>
      tls: true
      service: rtc-sfu

  middlewares:
    rtc-jwt-strip:
      stripPrefix:
        prefixes:
          - "/livekit/jwt"

  services:
    synapse:
      loadBalancer:
        servers:
          - url: "http://<IP of Synapse host>:8008"

    well-known:
      loadBalancer:
        servers:
          - url: "http://<IP of Nginx host>:8080"

    rtc-jwt:
      loadBalancer:
        servers:
          - url: "http://<IP of JWT host>:8081"

    rtc-sfu:
      loadBalancer:
        servers:
          - url: "http://<IP of SFU host>:7880"
```

Let's briefly walk through what is happening here:

* The `synapse` router takes care of all client and federation traffic arriving at `matrix.yourdomain.tld`.
* The `well-known` router hands everything on the root domain over to our Nginx, which serves the delegation files we set up earlier, so clients know to contact `matrix.yourdomain.tld` instead.
* The two `rtc-*` routers split the traffic on `matrix-rtc.yourdomain.tld` by path: requests to `/livekit/jwt/sfu/get` and `/livekit/jwt/healthz` belong to the JWT service, everything else is the SFU itself.
For the JWT service, we additionally strip the `/livekit/jwt` prefix, as the service does not expect it.
* One thing is also important to mention: this Traefik HTTP configuration does **not** handle the media traffic. UDP `50100-50200` and TCP `7881` have to be opened in the firewall directly and forwarded to the LiveKit container without changing the port numbers (this can be done with e.g. Destination NAT in OPNsense).

Finally, we can start everything up:

```shell
docker compose up -d
```

## Wrapping up

And that's it! We now have a fully functional Matrix homeserver with voice channel support.

Of course, there is always room for improvement: one could set up automatic backups for the `synapse-db` and `synapse-data` folders, plug the whole thing into a monitoring stack (Grafana, Prometheus, ...). I'm also considering doing another blog post about everything related to the correct firewall setup, but only time will tell...
But those are exercises left to the reader for now, as they say I guess.

I hope this guide helped you get your own instance up and running, and maybe saved you one or two hours of piecing together scattered documentation.
If you run into any issues, feel free to reach out. Thanks for reading!

## Contact

If something isn't working like it should or you have trouble configuring something, just ping me on Matrix (@jatsqi:quesoke.de) and we can have a look. As always, these setups are far away from being trivial, so some minor or major hiccups are to be expected I think.