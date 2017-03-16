# Introduction

Bitsy is a small, fast, embeddable, durable in-memory [graph database] that implements [Apache Tinkerpop]. 

## Features

* Support for [Apache Tinkerpop] aka Tinkerpop3
* [ACID] guarantees on transactions
* Designed for multi-threaded OLTP applications
* Implements optimistic concurrency control
* Data stored in readable text files
* Serialization using the [Jackson JSON processor]
* Recovers cleanly from power failures and crashes provided the underlying file system supports metadata journaling, like NTFS, ext3, ext4, XFS and JFS (not FAT32 or ext2)
* High read and write throughputs in multi-threaded environments
* Supports online backups through a JMX interface

## Getting started

### Embedding Bitsy

#### Maven

(Coming soon) You can add Bitsy and its dependencies to your project by adding this dependency: 

```
<dependency>
  <groupId>com.lambdazen.bitsy</groupId>
  <artifactId>bitsy</artifactId>
  <version>3.0.0</version>
</dependency>
```

#### Snapshots from Sonatype

You can use 3.0.0-SNAPSHOT till 3.0.0 is released. 

Snapshots are hosted in the Sonatype OSS Maven Repository at https://oss.sonatype.org/content/repositories/snapshots/com/lambdazen/bitsy/bitsy/. You can configure this repository by following [these instructions](http://maven.apache.org/guides/mini/guide-multiple-repositories.html). The pom.xml should typically have an additional section that looks like this:

```
<repositories>
  <repository>
    <id>sonatype-snapshots</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
  </repository>
</repositories>
```

### Using Bitsy

The following code snippet shows how Bitsy can be launched and stopped: 

```java
import java.nio.file.Path;
import com.lambdazen.bitsy.BitsyGraph;

public class Test {
    public static void main(String[] args) {
        Path dbPath = Paths.get("...path to a directory...");

        // Open the database
        BitsyGraph myGraph = new BitsyGraph(dbPath);

        ... use myGraph in any number of threads

        // Close the database
        myGraph.shutdown();
    }
}
```

You can use the BitsyAutoReloadingGraph instead of BitsyGraph for a more permissive Tinkerpop3 implementation that automatically reloads vertices and edges when accessed outside the scope of a transaction. 

**Note**: The above example uses the simple constructor for BitsyGraph. Refer to [Tuning Bitsy](TuningBitsy.md) for other constructors, including a memory-only (non-durable) database constructor. 

## Deep dive

[This presentation](http://www.slideshare.net/lambdazen/bitsy-graphdatabase) provides an overview of Bitsy's design principles and features. The improvements in version 1.5 are summarized [in this presentation](http://www.slideshare.net/lambdazen/bitsy15). 

The following Wiki pages go into a little more detail:

* [Design Principles](DesignPrinciples.md): _No Seek_, _No Socket_ and _No SQL_
* [Optimistic concurrency](OptimisticConcurrency.md): Covers the concurrency control and best practices to retry transactions
* [Write algorithms](WriteAlgorithms.md): Details the different write algorithms along with the threads, buffers and logs used
* [Serialization format](SerializationFormat.md): Specifies the JSON format for the various records in the database files
* [Benchmarks](Benchmarks.md): Illustrates the read and write throughputs in a multi-threaded OLTP setting
* [Tuning Bitsy](TuningBitsy.md): Covers the different BitsyGraph settings and how they can be changed
* [Monitoring and Management](MonitoringAndManagement.md): Covers JMX and SLF4J integration
* [Backup and Restore](BackupAndRestore.md): Discusses offline/online backup and restore procedures
* [Integrating with Rexster](IntegratingWithRexster.md): Discusses integration with Rexster
* [Large Objects](LargeObjects.md): Handling large objects outside of Bitsy
* [Fancy Indexes](FancyIndexes.md): Maintaining Lucene and Lucene-like indexes outside of Bitsy
* [Roadmap](Roadmap.md): Lists planned releases

## Licensing

Bitsy is available under the [Apache 2.0 License](http://www.apache.org/licenses/LICENSE-2.0). 

[Apache Tinkerpop]: http://tinkerpop.apache.org/
[graph database]: http://en.wikipedia.org/wiki/Graph_database
[ACID]: http://en.wikipedia.org/wiki/ACID
[Downloads Page]: https://bitbucket.org/lambdazen/bitsy/downloads
[OLTP]: http://en.wikipedia.org/wiki/Online_transaction_processing
[Jackson JSON processor]: http://wiki.fasterxml.com/JacksonHome


