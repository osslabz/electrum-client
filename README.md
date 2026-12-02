# Electrum Client

[![License](https://img.shields.io/github/license/osslabz/electrum-client)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/electrum-client/build-on-push.yml?branch=dev&label=build&logo=git)](https://github.com/osslabz/electrum-client/actions/workflows/build-on-push.yml)
[![Release](https://img.shields.io/github/actions/workflow/status/osslabz/electrum-client/release.yml?branch=dev&label=release&logo=semanticrelease)](https://github.com/osslabz/electrum-client/actions/workflows/release.yml)
[![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/net/osslabz/electrum-client/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/net/osslabz/electrum-client/README.md)
[![Maven Central](https://img.shields.io/maven-central/v/net.osslabz/electrum-client?label=Maven%20Central)](https://central.sonatype.com/artifact/net.osslabz/electrum-client)

JSON-RPC client for Electrum servers, built on Java NIO.

## Installation

Requires Java 21 or later.

```xml
<dependency>
    <groupId>net.osslabz</groupId>
    <artifactId>electrum-client</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Snapshots

Every push to `dev` publishes the next version as a `-SNAPSHOT` to Central's snapshot repository. Maven doesn't
search that repository by default, so a build that wants a snapshot declares it:

```xml
<repositories>
    <repository>
        <id>central-snapshots</id>
        <url>https://central.sonatype.com/repository/maven-snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

## Usage

```java
import java.io.IOException;
import java.util.List;
import net.osslabz.bitcoin.Network;
import net.osslabz.electrum.ElectrumClient;
import net.osslabz.electrum.result.ServerVersion;
import net.osslabz.electrum.result.TxListEntry;

class Example {

    void query() throws IOException {
        try (ElectrumClient client = new ElectrumClient(Network.MAIN_NET, "blockstream.info", 110)) {
            ServerVersion version = client.getServerVersion();
            List<TxListEntry> history = client.addressGetHistory("bc1qe5adquf84x5hss2kwz05f4xy4jglc5ldyjuldt");
            System.out.println(version.name() + ": " + history.size() + " transactions");
        }
    }
}
```

`Network` comes from `net.osslabz.bitcoin` in [bitcoin-commons](https://github.com/osslabz/bitcoin-commons).

## Development

Tests tagged `live` call a public Electrum server and are excluded from the build. Run them with:

```bash
mvn test -Dgroups=live -Dsurefire.excluded.groups=
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
