What this repo's [`convox.yml`](https://github.com/TimeZHero/laravel-production-ready/blob/main/convox.yml) runs, and where each Convox-specific setting is explained. The best-practices pages apply on any platform; this path covers what Convox adds on top.

## Services

One image runs as three services. Each picks its role through its command and states its own migration policy (see [Container Startup](Container-Startup)).

| Service | Command | Scale | Details |
| --- | --- | --- | --- |
| `app` | the image's `CMD` (web server on port 8080) | 1–30, autoscaled on CPU and memory | [Timeouts and Shutdown](Timeouts-and-Shutdown), [Sizing](Sizing#web-app) |
| `queue` | `php artisan queue:work …` | 0–1, woken by KEDA on the first SQS message | [Queue on SQS](Queue-on-SQS), [Sizing](Sizing#queue-workers) |
| `scheduler` | `php artisan schedule:work --whisper` | 1 | [Scheduler](Scheduler) |

Every service shares the same hardened `securityContext` and writable volumes, declared once under `x-shared` (see [Security Context](Security-Context)).

## Resources

| Resource | Type | Notes |
| --- | --- | --- |
| `db` | `mariadb`, version `12` (the 12.3 LTS) | `storage: 2` GiB volume (Convox default 10). Zonal disk: the rack needs a node in its zone |
| `redis` | `redis` template running `valkey/valkey:9` | No volume: data is lost when the pod restarts. Fine for cache and locks, not for sessions you care about |

`type` picks Convox's template (objects, port, connection variables such as `DB_URL` and `REDIS_URL`); `image` only swaps the container. Convox recommends containerized resources for development and staging: for production durability use the managed `rds-*` and `elasticache-*` types.

## Deploying

Pass the build args with `convox deploy` (see [Environment Variables](Environment-Variables)). `convox deploy` exits non-zero when Convox rolls the release back (see [Deploy Failure Detection](Deploy-Failure-Detection)).

## Once per Rack and App

- **Rack:** apply the settings in [`rack.json`](https://github.com/TimeZHero/laravel-production-ready/blob/main/rack.json), reading [Rack Parameters](Rack-Parameters) first: some recreate the load balancer or replace nodes.
- **App:** `convox apps params set EnvironmentScope=service -a <app>` (see [Environment Scope](Environment-Scope)). App parameters live on the app, not in any file.
- **Per environment, outside Convox:** the SQS queue and its IAM permissions ([Queue on SQS](Queue-on-SQS)), and an IAM policy for S3 if you use [AWS Pod Identity](AWS-Pod-Identity).

---

[Home](Home) · Deploying on Convox | [Rack Parameters](Rack-Parameters) →
