# TOCW Demo

* To compile worker: 

```bash
COMPOSE_DOCKER_CLI_BUILD=1 DOCKER_BUILDKIT=1 docker compose -f <(envsubst < docker-compose.yml) -f <(envsubst < demo-indirect-invocation.yml) build --build-arg WORKER_MODE_ARG=offchain-worker
```
* To Run

```bash
docker-compose -f <(envsubst < docker-compose.yml) -f <(envsubst < demo-indirect-invocation.yml) up --exit-code-from demo-indirect-invocation
```

* Necessary environment variables from [here](https://api.portal.trustedservices.intel.com/developer):
   * `export IAS_EPID_SPID=...`
   * `export IAS_EPID_KEY=...`
