## [](#welcome!)Welcome!

First off, thank you for your contribution! 🎉🚀💯

Please check out the [Apache Code of Conduct](https://www.apache.org/foundation/policies/conduct.html) to find out more about the Apache Way and our [Get Involved resource](https://shardingsphere.apache.org/community/en/involved/contribute/) for a quick start guide.

### [](#how-can-you-support-the-shardingsphere-community)How can you support the ShardingSphere community?

Contributions can be made in many ways:

1.  Help others in the issues

*   Help solve problems with the issues
    
*   Remind the authors to provide a demo if they are reporting for a bug
    
*   Try to reproduce the problem as described in the issues
    

2.  Make pull requests to fix bugs or implement new features
    
3.  Help with editing or translating the documents
    
4.  Discuss in the [mailing list](https://lists.apache.org/list.html?dev@shardingsphere.apache.org)
    
5.  Join the ShardingSphere [Slack community](https://app.slack.com/client/T026JKU2DPF/C026MLH7F34)
    
6.  Spread the word! Tweet or engage with [@ShardingSphere](https://twitter.com/ShardingSphere) on Twitter
    
7.  Bit of a writer? Consider submitting a piece for publication on the [ShardingSphere Medium](https://shardingsphere.medium.com/) page and [official blog](https://shardingsphere.apache.org/blog/en/material/) and we will feature you on all our media channels as well
 
## [](#how-to-build)How to Setup Your Dev Environment?   

The [following guide](https://shardingsphere.apache.org/community/en/involved/contribute/dev-env/) helps you to set up the developing environment for ShardingSphere.

Inside you’ll find everything you need for your software environment setup with examples, including:

1.  JDK 11 or higher Installation
2.  Environment Variable Set Up
3.  IDEA Download and Install
4.  IDEA Clone Code
5.  How to Compile Project and Environment

Once done, your ShardingSphere environment will be set, and you’ll be able to participate in the project’s community building.

## [](#Guide)Guide

*   New Contributor Guide: Feel free to check the [Contributor’s Guide](https://shardingsphere.apache.org/community/en/involved/contribute/contributor/) too for more info on Developer Flow and quickly learn how to contribute.
    
*   Committer Guide: We follow the Apache Community’s process on accepting a [new committer](https://shardingsphere.apache.org/community/en/involved/committer/). Active contributors will be invited by ShardingSphere PMCs and Committers to join them in becoming a Committer or PMC.

## [](#how-to-Build)How to Build

### Build Apache ShardingSphere

```bash
./mvnw clean install -Prelease,default-dep -T1C
```

Or a faster way:
```bash
./mvnw clean install -Prelease -T1C -DskipTests -Djacoco.skip=true -Dcheckstyle.skip=true -Drat.skip=true -Dmaven.javadoc.skip=true -B
```

Or if you need a docker image of ShardingSphere-Proxy:
```bash
./mvnw clean install -Prelease,docker -T1C -DskipTests -Djacoco.skip=true -Dcheckstyle.skip=true -Drat.skip=true -Dmaven.javadoc.skip=true -B
```

### Optional Modules

Due to the different dependencies of various database types, component conflicts often occur.

We have decided to package and compile the database types as optional independent modules, `default-dep` is the default profile.

When compiling artifacts that require the use of the default database type, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,default-dep -DskipTests
```

When compiling artifacts that require different database types, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,db-xxx1,db-xxx2 -DskipTests
```

Supported database types in profile list:

| Profile       | Database types                                 |
|---------------|------------------------------------------------|
| default-dep   | PostgreSQL、MySQL、Oracle、SQLServer、openGauss |
| db-postgresql | PostgreSQL                                     |
| db-mysql      | MySQL                                          |
| db-oracle     | Oracle                                         |
| db-sqlserver  | SQLServer                                      |
| db-opengauss  | openGauss                                      |
| db-firebird   | FireBird                                       |
| db-hive       | Hive                                           |
| db-presto     | Presto                                         |
| db-clickhouse | ClickHouse                                     |
| db-doris      | Doris                                          |
| db-mariadb    | MariaDB                                        |

When compiling artifacts that require different authority manager types, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,authority-xxx -DskipTests
```

Supported authority manager types in profile list:

| Profile            | Authority manager types    |
|--------------------|----------------------------|
| authority-simple   | Simple authority manager   |
| authority-database | Database authority manager |

When compiling artifacts that require different transaction manager types, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,transaction-xxx -DskipTests
```

Supported transaction manager types in profile list:

| Profile              | Transaction manager types    |
|----------------------|------------------------------|
| transaction-atomikos | Atomikos transaction manager |
| transaction-narayana | Narayana transaction manager |
| transaction-seata    | Seata transaction manager    |

When compiling artifacts that require different SQL translator types, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,sql-translator-xxx -DskipTests
```

Supported SQL translator types in profile list:

| Profile               | SQL translator types  |
|-----------------------|-----------------------|
| sql-translator-native | Native SQL translator |


When compiling artifacts that require different registry center types, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,mode-repo-xxx -DskipTests
```

Supported registry center types in profile list:

| Profile             | Registry center types |
|---------------------|-----------------------|
| mode-repo-memory    | Memory                |
| mode-repo-jdbc      | JDBC                  |
| mode-repo-zookeeper | ZooKeeper             |
| mode-repo-etcd      | ETCD                  |

When compiling artifacts that require different features, please use the following command:

```shell
./mvnw clean install -B -P-dev,release,feature-xxx1,feature-xxx2 -DskipTests
```

Supported feature types in profile list:：

| Profile                         | feature types          |
|---------------------------------|------------------------|
| feature-database-time-service   | Get date from database |
| feature-sharding                | Standard Sharding      |
| feature-sharding-mysql          | MySQL Sharding         |
| feature-broadcast               | Broadcast Table        |
| feature-readwrite-splitting     | Readwrite-Splitting    |
| feature-shadow                  | Shadow Database        |
| feature-encrypt                 | Encrypt                |
| feature-mask                    | Mask                   |

Profile defined a default profile which name is `default-dep`, 
It provides database types for PostgreSQL, MySQL, Oracle, SQLServer, openGauss; 
and registry center types for JDBC, ZooKeeper, ETCD.

Artifact:

```
shardingsphere-distribution/shardingsphere-src-distribution/target/apache-shardingsphere-${latest.release.version}-src.zip  # Source code package of Apache ShardingSphere
shardingsphere-distribution/shardingsphere-jdbc-distribution/target/apache-shardingsphere-${latest.release.version}-shardingsphere-jdbc-bin.tar.gz  # Binary package of ShardingSphere-JDBC
shardingsphere-distribution/shardingsphere-proxy-distribution/target/apache-shardingsphere-${latest.release.version}-shardingsphere-proxy-bin.tar.gz  # Binary package of ShardingSphere-Proxy
```



    
