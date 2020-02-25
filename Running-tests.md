I had issues with running test suite recently so I've decided to document the hurdles I had to overcome.

## Unit tests

These are normally run with `go test .`, `make test` is also an option. The problem I had is that integration and end-to-end test also run (and they shouldn't). The later take more than 10 minutes for me and the test times out. It is possible to disable the timeout. Still end-to-end tests fail if launched this way since they require some environment variables to be set.

## End-to-end tests

To have the environment properly set, use the following command:

```VPP_IMG=c69cc5193909 ./tests/e2e/run_e2e.sh```

A Docker image with `vpp` is needed. Please replace `c69cc5193909` with the image id. Stock images don't work since we need a custom-built vpp. One can build the image locally using the following `Dockerfile` (assumes vpp packages are in the current directory):

```
FROM ubuntu:eoan

RUN apt-get update && apt-get install -y --no-install-recommends \
		apt-transport-https \
		ca-certificates \
		curl \
		gnupg \
		iproute2 \
		iputils-ping \
 	&& rm -rf /var/lib/apt/lists/*


WORKDIR /vpp

COPY *.deb /vpp/

RUN set -eux; \
	apt-get update && apt-get install -y -V ./*.deb; \
	dpkg-query -f '${Version}\n' -W vpp > /vpp/version; \
	rm -rf vom*.deb vpp-dbg*.deb; \
	rm -rf /var/lib/apt/lists/*;

RUN mkdir -p /var/log/vpp

CMD ["/usr/bin/vpp", "-c", "/etc/vpp/startup.conf"]
```

## Integration tests

Use the following command:

```
VPP_IMG=c69cc5193909 ./tests/integration/vpp_integration.sh
```

Please replace `c69cc5193909` with the app Docker image id. Check the section about end-to-end tests to find out how to get one.