# Docker

## Installation

At the root of the git repository, build the image.

```
$ docker build -t rtorrent-flood .
```

Then create an run a container from the image:

```
$ docker run --name rtorrent-flood -e RTORRENT_SCGI_HOST=$host -p $h_port:$c_port rtorrent-flood
```

Where:
+ `$host` is the IP address of the rTorrent SCGI host, ex: `127.0.0.1`
+ `$h_port` is the host port, the one that will be exposed
+ `$c_port` is the container port

Example: 

```
$ docker run --name rtorrent-flood -e RTORRENT_SCGI_HOST=127.0.0.1 -p 80:3000 rtorrent-flood
```

## Configuration

Some environment variables that can be changed:

* `FLOOD_BASE_URI`: 
* `FLOOD_SECRET`: 
* `RTORRENT_SCGI_HOST`: 
* `RTORRENT_SCGI_PORT`:
* `RTORRENT_SOCK`:
* `FLOOD_ENABLE_SSL`:

## Architecture

The docker container includes a volume at `/data`, which is where the database will be located. Additionally, you can place your SSL files there, `/data/flood_ssl.key` and `/data/flood_ssl.cert`. Set `FLOOD_ENABLE_SSL` to `true` to enable their use if present. Additionally, a local rTorrent socket file located at `/data/rtorrent.sock` can be used if `RTORRENT_SOCK` is set to `true`.