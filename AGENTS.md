# Agent instructions

ThingsBoard is a multi-module Maven reactor (`pom.xml` at repo root). Run all commands from the repository root unless noted.

## Module map

| Module | Path | Package root | Role |
|--------|------|--------------|------|
| `application` | `application/` | `org.thingsboard.server` | Spring Boot server (`ThingsboardServerApplication`), REST API, transports, tests |
| `dao` | `dao/` | `org.thingsboard.server.dao` | Persistence layer (PostgreSQL, Cassandra, Redis) |
| `ui-ngx` | `ui-ngx/` | Angular app (`src/app/`) | Web UI (Angular 20, Yarn); built via `frontend-maven-plugin` |

Other top-level modules: `common/`, `rule-engine/`, `transport/`, `msa/`, `edqs/`, `tools/`, `rest-client/`, `monitoring/`, `netty-mqtt/`.

## Build

Full reactor build (parallel threads = CPU cores):

```bash
export MAVEN_OPTS="-Xmx1024m"
export NODE_OPTIONS="--max_old_space_size=4096"
mvn -T1C clean install
```

Fast build (skip tests and packaging artifacts not needed for dev/test):

```bash
mvn -T1C clean install -DskipTests -Dpkg.skip=true
```

Build a single module and its dependencies:

```bash
mvn -T1C clean install -pl application -am
mvn -T1C clean install -pl dao -am
mvn -T1C clean install -pl ui-ngx -am
```

## Test

All modules:

```bash
export MAVEN_OPTS="-Xmx1024m"
export SUREFIRE_JAVA_OPTS="-Xmx1200m -Xss256k -XX:+ExitOnOutOfMemoryError"
mvn test
```

Per-module (after `mvn clean install -DskipTests -Dpkg.skip=true`):

```bash
mvn test -pl dao
mvn test -pl application
```

Application tests by package (parallel):

```bash
mvn test -pl application -Dtest='org.thingsboard.server.controller.**' -DforkCount=6 -Dparallel=classes
mvn test -pl application -Dtest='org.thingsboard.server.service.**' -DforkCount=6 -Dparallel=packages
```

See `TEST_FAST.md` for additional split test invocations.

## Lint

Apache license header check (all Java/modules):

```bash
mvn -T1C license:check
```

Format license headers:

```bash
mvn -T1C license:format
```

Angular ESLint (`ui-ngx`):

```bash
cd ui-ngx && yarn install --non-interactive && yarn lint
```

Or from repo root via Maven (runs `ng lint` in `ui-ngx/`):

```bash
mvn -pl ui-ngx -DskipTests com.github.eirslett:frontend-maven-plugin:yarn -Dfrontend.yarn.arguments=lint
```
