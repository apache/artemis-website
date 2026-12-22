---
layout: default_md
title: Artemis 2.58.0 Release Notes
title-class: page-title-artemis
type: artemis
---
 - [A list of commits](commit-report-2.58.0).

 - Please see the ["Versions"](https://artemis.apache.org/components/artemis/documentation/latest/versions.html) chapter in the User Guide for upgrade instructions.

**Note:** As part of [establishing Apache Artemis](/news/artemis-tlp) as an independent project, the [Maven groupId has switched to _org.apache.artemis_](/artemis-tlp-groupid-migration).

**Note**: This release requires use of Java 17 or above.


## Bugs Fixed

* [ARTEMIS-5780](https://issues.apache.org/jira/browse/ARTEMIS-5780) - Ensure full MQTT session clean-up on restart 
* [ARTEMIS-5975](https://issues.apache.org/jira/browse/ARTEMIS-5975) - AMQP Message are underestimated by at least 1/4 of their real memory usage.
* [ARTEMIS-6064](https://issues.apache.org/jira/browse/ARTEMIS-6064) - anycast prefix added on conflicting configs
* [ARTEMIS-6154](https://issues.apache.org/jira/browse/ARTEMIS-6154) - Broker reports negative number of messages in queue
* [ARTEMIS-6190](https://issues.apache.org/jira/browse/ARTEMIS-6190) - MQTT Will message properties propagation
* [ARTEMIS-6191](https://issues.apache.org/jira/browse/ARTEMIS-6191) - MQTT QoS 1 messages are delivered out of order
* [ARTEMIS-6199](https://issues.apache.org/jira/browse/ARTEMIS-6199) - Repeated "Cannot find binding healthcheck" and eventual "OutOfMemoryError"
* [ARTEMIS-6207](https://issues.apache.org/jira/browse/ARTEMIS-6207) - Fix race in ActiveMQServerStartupTest
* [ARTEMIS-6222](https://issues.apache.org/jira/browse/ARTEMIS-6222) - Slow consumer detection false positive after idle periods
* [ARTEMIS-6223](https://issues.apache.org/jira/browse/ARTEMIS-6223) - MQTT clean session/start can leak durable QoS2 caches
* [ARTEMIS-6233](https://issues.apache.org/jira/browse/ARTEMIS-6233) - Fix MessageSerializerTest on Windows
* [ARTEMIS-6241](https://issues.apache.org/jira/browse/ARTEMIS-6241) - Mitigate potential QoS 2 races
* [ARTEMIS-6262](https://issues.apache.org/jira/browse/ARTEMIS-6262) - Potential MQTT subscription queue name collision
* [ARTEMIS-6263](https://issues.apache.org/jira/browse/ARTEMIS-6263) - Remove redundant protocol manager code
* [ARTEMIS-6268](https://issues.apache.org/jira/browse/ARTEMIS-6268) - Page writes can prematurely satisfy delayed commit completions
* [ARTEMIS-6276](https://issues.apache.org/jira/browse/ARTEMIS-6276) - artemis.cmd fails with error 'NO_ARTEMIS_OOME_DUMP' is not recognized as an internal or external command
* [ARTEMIS-6280](https://issues.apache.org/jira/browse/ARTEMIS-6280) - Perf client hangs on Ctrl+C when running with 0 consumers
* [ARTEMIS-6284](https://issues.apache.org/jira/browse/ARTEMIS-6284) - Make MQTT cache removal transactional
* [ARTEMIS-6291](https://issues.apache.org/jira/browse/ARTEMIS-6291) - The user CLI commands ignore baseDir JAAS option
* [ARTEMIS-6292](https://issues.apache.org/jira/browse/ARTEMIS-6292) - Duplicate MQTT packet ID correlation keys
* [ARTEMIS-6293](https://issues.apache.org/jira/browse/ARTEMIS-6293) - MQTT packet ID state can leak
* [ARTEMIS-6294](https://issues.apache.org/jira/browse/ARTEMIS-6294) - Race between MQTT subscription and publishing retained message
* [ARTEMIS-6296](https://issues.apache.org/jira/browse/ARTEMIS-6296) - Node ID can be null in QuorumManager.vote()
* [ARTEMIS-6298](https://issues.apache.org/jira/browse/ARTEMIS-6298) - Redistribution fails with selectors and multiple local consumers
* [ARTEMIS-6299](https://issues.apache.org/jira/browse/ARTEMIS-6299) - Message can be lost when a bridge is stopped while reconnecting
* [ARTEMIS-6306](https://issues.apache.org/jira/browse/ARTEMIS-6306) - FederationConnectionConfiguration.encode writes retryInterval in place of maxRetryInterval
* [ARTEMIS-6308](https://issues.apache.org/jira/browse/ARTEMIS-6308) - Core federation: an address-policy's max-hops and a stream's share-connection are never read from broker.xml
* [ARTEMIS-6314](https://issues.apache.org/jira/browse/ARTEMIS-6314) - MQTT 5: a retained PUBLISH is not delivered to an established wildcard or shared subscription
* [ARTEMIS-6315](https://issues.apache.org/jira/browse/ARTEMIS-6315) - An updated queue filter is not kept in the queue's configuration, so queries report the old filter and a restart restores it
* [ARTEMIS-6316](https://issues.apache.org/jira/browse/ARTEMIS-6316) - AMQP to Core conversion of an amqp-value body of another type copies the wrong bytes from a pooled buffer
* [ARTEMIS-6318](https://issues.apache.org/jira/browse/ARTEMIS-6318) - ConnectionPeriodicExpiryPlugin configured in broker-plugins, as the manual shows, stops the broker: the parser requires an ActiveMQServerPlugin
* [ARTEMIS-6319](https://issues.apache.org/jira/browse/ARTEMIS-6319) - Messages in S&amp;F queues not forwarded
* [ARTEMIS-6320](https://issues.apache.org/jira/browse/ARTEMIS-6320) - Memory Leak in PagingManager start / stop
* [ARTEMIS-6327](https://issues.apache.org/jira/browse/ARTEMIS-6327) - AMQPBridgeSender.setRemoteOpenHandler sets the remote close handler
* [ARTEMIS-6328](https://issues.apache.org/jira/browse/ARTEMIS-6328) - AMQP bridge to-address durable subscription ignores the auto-delete-durable-subscription settings and is auto-deleted by default
* [ARTEMIS-6332](https://issues.apache.org/jira/browse/ARTEMIS-6332) - artemis perf client and perf producer hang after a ConcurrentModificationException in AsyncJms2ProducerFacade.onSendCompleted
* [ARTEMIS-6335](https://issues.apache.org/jira/browse/ARTEMIS-6335) - CLI Producer will send one extra message on the first batch when using --commit-interval
* [ARTEMIS-6337](https://issues.apache.org/jira/browse/ARTEMIS-6337) - Joined XA Transactions could have race issues
* [ARTEMIS-6340](https://issues.apache.org/jira/browse/ARTEMIS-6340) - ActiveMQBasicSecurityManager silently accepts users it cannot store when persistence is disabled
* [ARTEMIS-6344](https://issues.apache.org/jira/browse/ARTEMIS-6344) - An instance's bin\artemis.cmd ignores JAVA_ARGS_APPEND: it reads %$JAVA_ARGS_APPEND%
* [ARTEMIS-6345](https://issues.apache.org/jira/browse/ARTEMIS-6345) - MQTT subscriber can starve due to flow-control
* [ARTEMIS-6346](https://issues.apache.org/jira/browse/ARTEMIS-6346) - MQTT subscriber flow-control not thread safe
* [ARTEMIS-6348](https://issues.apache.org/jira/browse/ARTEMIS-6348) - The security chapter's "artemis run -Dsecurityconfig..." examples fail with "Unknown option"
* [ARTEMIS-6349](https://issues.apache.org/jira/browse/ARTEMIS-6349) - The perf-tools chapter's Case 3 splits --show-latency across two lines and quotes an error perf client does not print
* [ARTEMIS-6350](https://issues.apache.org/jira/browse/ARTEMIS-6350) - MQTT can leak entries in JournalHashMapProvider
* [ARTEMIS-6351](https://issues.apache.org/jira/browse/ARTEMIS-6351) - perf producer with --commit-interval loses its last, uncommitted messages on close, and perf client then waits for them forever
* [ARTEMIS-6352](https://issues.apache.org/jira/browse/ARTEMIS-6352) - MQTT durable state not updated with new session expiry interval on DISCONNECT
* [ARTEMIS-6353](https://issues.apache.org/jira/browse/ARTEMIS-6353) - perf client and perf consumer --tx never commit: the session is transacted, but each message is only acknowledged
* [ARTEMIS-6355](https://issues.apache.org/jira/browse/ARTEMIS-6355) - perf client cannot consume messages sent by perf producer: the latency is negative and every message is redelivered
* [ARTEMIS-6357](https://issues.apache.org/jira/browse/ARTEMIS-6357) - An XA commit refused for its kind (one phase for a prepared branch, or two phase for one not prepared) removes the branch until the broker restarts
* [ARTEMIS-6358](https://issues.apache.org/jira/browse/ARTEMIS-6358) - MQTT: concurrent retained-message publishes to a new topic race on retain-queue creation (AMQ229019)
* [ARTEMIS-6361](https://issues.apache.org/jira/browse/ARTEMIS-6361) - Duplicate ID cache: when an ID is held in two slots, overwriting the older slot forgets the ID
* [ARTEMIS-6364](https://issues.apache.org/jira/browse/ARTEMIS-6364) - Cluster-connection address filter ignored: QueueInfo.matchesAddress always returns true
* [ARTEMIS-6370](https://issues.apache.org/jira/browse/ARTEMIS-6370) - AMQP Large Message Delivery Loop on Cached/On-Disk Size Mismatch
* [ARTEMIS-6380](https://issues.apache.org/jira/browse/ARTEMIS-6380) - Incorrect handling password change
* [ARTEMIS-6381](https://issues.apache.org/jira/browse/ARTEMIS-6381) - Page cleanup can lose messages
* [ARTEMIS-6382](https://issues.apache.org/jira/browse/ARTEMIS-6382) - Race in page cursor can corrupt paging state
* [ARTEMIS-6383](https://issues.apache.org/jira/browse/ARTEMIS-6383) - MQTT QoS 2 resiliency soak tests are flaky
* [ARTEMIS-6385](https://issues.apache.org/jira/browse/ARTEMIS-6385) - MaxMessagesPagingTest.testFailMaxMessageGlobal is flaky
* [ARTEMIS-6386](https://issues.apache.org/jira/browse/ARTEMIS-6386) - SocksProxyTest is flaky
* [ARTEMIS-6387](https://issues.apache.org/jira/browse/ARTEMIS-6387) - RecoverTest.testRecover is flaky
* [ARTEMIS-6390](https://issues.apache.org/jira/browse/ARTEMIS-6390) - Cluster bridge can stall permanently when producer credit grant races with acquireCredits
* [ARTEMIS-6391](https://issues.apache.org/jira/browse/ARTEMIS-6391) - Cluster bridge gives up for good when its ServerLocator was never initialized
* [ARTEMIS-6392](https://issues.apache.org/jira/browse/ARTEMIS-6392) - MQTT subscriptions can be silently lost when a client reconnects with the same client ID
* [ARTEMIS-6393](https://issues.apache.org/jira/browse/ARTEMIS-6393) - Empty paging files are not being deleted
* [ARTEMIS-6395](https://issues.apache.org/jira/browse/ARTEMIS-6395) - Two MQTT connections can hold the same client ID at once
* [ARTEMIS-6397](https://issues.apache.org/jira/browse/ARTEMIS-6397) - ASYNCIO journal stops reusing write buffers after the file factory restarts
* [ARTEMIS-6398](https://issues.apache.org/jira/browse/ARTEMIS-6398) - Intermittent 20+ minute startup in PagingManagerImpl.rebuildCounters transaction-map copy
* [ARTEMIS-6400](https://issues.apache.org/jira/browse/ARTEMIS-6400) - Core session handler leaked on connection failure
* [ARTEMIS-6405](https://issues.apache.org/jira/browse/ARTEMIS-6405) - Mitigate Paho MQTT client hang in tests
* [ARTEMIS-6407](https://issues.apache.org/jira/browse/ARTEMIS-6407) - STOMP MULTICAST subscription queue created as anycast
* [ARTEMIS-6410](https://issues.apache.org/jira/browse/ARTEMIS-6410) - ReplicationFlowControlTests are failing
* [ARTEMIS-6412](https://issues.apache.org/jira/browse/ARTEMIS-6412) - The Will Message is not published after a DISCONNECT with Reason Code 0x04
* [ARTEMIS-6418](https://issues.apache.org/jira/browse/ARTEMIS-6418) - native.close should wait async callback to finish before actually closing it
* [ARTEMIS-6419](https://issues.apache.org/jira/browse/ARTEMIS-6419) - LastValueQueue keeps acknowledged messages in its last-value map when they are delivered directly
* [ARTEMIS-6420](https://issues.apache.org/jira/browse/ARTEMIS-6420) - AMQP Federation management object use wrong name for target resources
* [ARTEMIS-6421](https://issues.apache.org/jira/browse/ARTEMIS-6421) - An AMQP Federation or Bridge consumer can leak a credit tasks stuck on the queue scheduler
* [ARTEMIS-6425](https://issues.apache.org/jira/browse/ARTEMIS-6425) - AMQP Federation reconnect logs spurious debug unrelated to the failure cause

## New Features

* [ARTEMIS-6212](https://issues.apache.org/jira/browse/ARTEMIS-6212) - Support sending PUBREC(0x91) for duplicate PUBLISH with DUP=0
* [ARTEMIS-6260](https://issues.apache.org/jira/browse/ARTEMIS-6260) - Import Divert on export / import
* [ARTEMIS-6311](https://issues.apache.org/jira/browse/ARTEMIS-6311) - Preserve redelivery count after redistribution
* [ARTEMIS-6342](https://issues.apache.org/jira/browse/ARTEMIS-6342) - Add SequentialConnectionLoadBalancingPolicy for CORE clients
* [ARTEMIS-6379](https://issues.apache.org/jira/browse/ARTEMIS-6379) - Easily suppress log entries by code

## Improvements

* [ARTEMIS-5573](https://issues.apache.org/jira/browse/ARTEMIS-5573) - Make AMQP Size immutable
* [ARTEMIS-5948](https://issues.apache.org/jira/browse/ARTEMIS-5948) - Use jctools-core-jdk11 Unsafe-free varhandle replacements
* [ARTEMIS-6042](https://issues.apache.org/jira/browse/ARTEMIS-6042) - Improve ArtemisMBeanServerGuard.canInvoke implementation
* [ARTEMIS-6211](https://issues.apache.org/jira/browse/ARTEMIS-6211) - Clarify logging for duplicate QoS2 publish packets
* [ARTEMIS-6216](https://issues.apache.org/jira/browse/ARTEMIS-6216) - Improve print-data output with tables
* [ARTEMIS-6217](https://issues.apache.org/jira/browse/ARTEMIS-6217) - Mitigate spurious logging for MQTT during shutdown
* [ARTEMIS-6218](https://issues.apache.org/jira/browse/ARTEMIS-6218) - Avoid calling proxy.getMBeanInfo inside loop
* [ARTEMIS-6230](https://issues.apache.org/jira/browse/ARTEMIS-6230) - Improve memory footprint of PagingStoreImpl
* [ARTEMIS-6231](https://issues.apache.org/jira/browse/ARTEMIS-6231) - Allow AMQP Federation Queue receiver to request Queue creation
* [ARTEMIS-6242](https://issues.apache.org/jira/browse/ARTEMIS-6242) - Improve Table output overall
* [ARTEMIS-6251](https://issues.apache.org/jira/browse/ARTEMIS-6251) - Optimize MQTT packet ID correlation lookup
* [ARTEMIS-6264](https://issues.apache.org/jira/browse/ARTEMIS-6264) - TextFileCertificateLoginModule support normalisation of DN values from certificates
* [ARTEMIS-6283](https://issues.apache.org/jira/browse/ARTEMIS-6283) - Replace Derby by HSQL
* [ARTEMIS-6287](https://issues.apache.org/jira/browse/ARTEMIS-6287) - Don't copy sessions on every MQTT connection
* [ARTEMIS-6334](https://issues.apache.org/jira/browse/ARTEMIS-6334) - Optimize Transaction operation on sending messages
* [ARTEMIS-6354](https://issues.apache.org/jira/browse/ARTEMIS-6354) - The perf tools print their live statistics and summary as tables
* [ARTEMIS-6378](https://issues.apache.org/jira/browse/ARTEMIS-6378) - Allow graceful shutdown of a cluster node to be temporary
* [ARTEMIS-6438](https://issues.apache.org/jira/browse/ARTEMIS-6438) - Avoid calling proxy.getMBeanInfo inside loop

## Tests

* [ARTEMIS-6116](https://issues.apache.org/jira/browse/ARTEMIS-6116) - Fix tests for windows OS
* [ARTEMIS-6202](https://issues.apache.org/jira/browse/ARTEMIS-6202) - Add a few compatibility tests
* [ARTEMIS-6312](https://issues.apache.org/jira/browse/ARTEMIS-6312) - Extend JSON and YAML broker properties configuration full tests
* [ARTEMIS-6313](https://issues.apache.org/jira/browse/ARTEMIS-6313) - Add SSL engine-level test for acceptor cipher suite and protocol enforcement
* [ARTEMIS-6376](https://issues.apache.org/jira/browse/ARTEMIS-6376) - Add smoke tests for web console login authentication throttling
* [ARTEMIS-6439](https://issues.apache.org/jira/browse/ARTEMIS-6439) - Fix flaky LVQ test

## Tasks

* [ARTEMIS-5572](https://issues.apache.org/jira/browse/ARTEMIS-5572) - Officially deprecate colocation
* [ARTEMIS-5781](https://issues.apache.org/jira/browse/ARTEMIS-5781) - Deprecate AMQP Sender, Receiver and Peer options in AMQP broker connection
* [ARTEMIS-6219](https://issues.apache.org/jira/browse/ARTEMIS-6219) - JSON Broker properties can't configure certain paths
* [ARTEMIS-6220](https://issues.apache.org/jira/browse/ARTEMIS-6220) - JSON broker properties: AMQP uri ordering (silent data loss)
* [ARTEMIS-6221](https://issues.apache.org/jira/browse/ARTEMIS-6221) - Expand QoS 2 resiliency testing
* [ARTEMIS-6240](https://issues.apache.org/jira/browse/ARTEMIS-6240) - Reorganize some logger ids
* [ARTEMIS-6270](https://issues.apache.org/jira/browse/ARTEMIS-6270) - Downgrade Apache rat plugin version
* [ARTEMIS-6285](https://issues.apache.org/jira/browse/ARTEMIS-6285) - Use JDK version of ConcurrentHashSet
* [ARTEMIS-6286](https://issues.apache.org/jira/browse/ARTEMIS-6286) - Use concurrent map for MQTTStateManager instances
* [ARTEMIS-6295](https://issues.apache.org/jira/browse/ARTEMIS-6295) - Make MQTT QoS resiliency tests more robust
* [ARTEMIS-6297](https://issues.apache.org/jira/browse/ARTEMIS-6297) - Shore up gaps in MQTT documentation
* [ARTEMIS-6305](https://issues.apache.org/jira/browse/ARTEMIS-6305) - Mark Core Federation as deprecated
* [ARTEMIS-6317](https://issues.apache.org/jira/browse/ARTEMIS-6317) - Reuse code between MBean guards
* [ARTEMIS-6422](https://issues.apache.org/jira/browse/ARTEMIS-6422) - Remove findbugs-maven-plugin from pom.xml
* [ARTEMIS-6423](https://issues.apache.org/jira/browse/ARTEMIS-6423) - Remove maven-javadoc-plugin from reporting

## Dependency Upgrades

* [ARTEMIS-6198](https://issues.apache.org/jira/browse/ARTEMIS-6198) - Bump mockserver.version from 7.2.0 to 9.4.1
* [ARTEMIS-6204](https://issues.apache.org/jira/browse/ARTEMIS-6204) - Bump com.fasterxml.jackson:jackson-bom from 2.22.1 to 2.23.0
* [ARTEMIS-6205](https://issues.apache.org/jira/browse/ARTEMIS-6205) - Bump com.google.guava:guava from 33.6.0-jre to 33.8.0-jre
* [ARTEMIS-6206](https://issues.apache.org/jira/browse/ARTEMIS-6206) - Bump io.micrometer:micrometer-core from 1.17.0 to 1.18.0
* [ARTEMIS-6208](https://issues.apache.org/jira/browse/ARTEMIS-6208) - Bump com.hivemq:hivemq-mqtt-client from 1.3.17 to 1.4.2
* [ARTEMIS-6224](https://issues.apache.org/jira/browse/ARTEMIS-6224) - Bump io.netty:netty-tcnative-boringssl-static from 2.0.81.Final to 2.0.87.Final
* [ARTEMIS-6225](https://issues.apache.org/jira/browse/ARTEMIS-6225) - Bump selenium.version from 4.47.0 to 4.55.0
* [ARTEMIS-6226](https://issues.apache.org/jira/browse/ARTEMIS-6226) - Bump jline.version from 4.3.1 to 4.7.1
* [ARTEMIS-6227](https://issues.apache.org/jira/browse/ARTEMIS-6227) - Bump org.apache.groovy:groovy-all from 5.1.0 to 6.0.1
* [ARTEMIS-6228](https://issues.apache.org/jira/browse/ARTEMIS-6228) - Bump org.easymock:easymock from 5.6.0 to 5.7.0
* [ARTEMIS-6229](https://issues.apache.org/jira/browse/ARTEMIS-6229) - Bump org.apache.felix:maven-bundle-plugin from 6.1.0 to 6.2.0
* [ARTEMIS-6236](https://issues.apache.org/jira/browse/ARTEMIS-6236) - Bump activemq5-version from 5.19.10 to 5.19.12
* [ARTEMIS-6238](https://issues.apache.org/jira/browse/ARTEMIS-6238) - Bump jetty.version from 12.1.12 to 12.1.16
* [ARTEMIS-6239](https://issues.apache.org/jira/browse/ARTEMIS-6239) - Bump slf4j.version from 2.0.18 to 2.0.20
* [ARTEMIS-6250](https://issues.apache.org/jira/browse/ARTEMIS-6250) - Bump org.apache.maven.plugin-tools:maven-plugin-annotations from 3.15.2 to 3.16.0
* [ARTEMIS-6252](https://issues.apache.org/jira/browse/ARTEMIS-6252) - Bump netty.version from 4.1.137.Final to 4.1.142.Final
* [ARTEMIS-6254](https://issues.apache.org/jira/browse/ARTEMIS-6254) - Bump org.codehaus.mojo:build-helper-maven-plugin from 3.6.1 to 3.9.0
* [ARTEMIS-6255](https://issues.apache.org/jira/browse/ARTEMIS-6255) - Bump zookeeper.version from 3.9.5 to 3.10.0
* [ARTEMIS-6256](https://issues.apache.org/jira/browse/ARTEMIS-6256) - Bump org.codehaus.mojo:exec-maven-plugin from 3.6.3 to 3.8.0
* [ARTEMIS-6257](https://issues.apache.org/jira/browse/ARTEMIS-6257) - Bump org.codehaus.mojo:javacc-maven-plugin from 3.2.0 to 3.3.1
* [ARTEMIS-6258](https://issues.apache.org/jira/browse/ARTEMIS-6258) - Bump bc-java-version from 1.85 to 1.87
* [ARTEMIS-6259](https://issues.apache.org/jira/browse/ARTEMIS-6259) - Bump version.batavia from 1.0.15.Final to 1.0.16.Final
* [ARTEMIS-6265](https://issues.apache.org/jira/browse/ARTEMIS-6265) - Bump org.asciidoctor:asciidoctorj-pdf from 2.3.23 to 2.3.28
* [ARTEMIS-6267](https://issues.apache.org/jira/browse/ARTEMIS-6267) - Bump com.nimbusds:nimbus-jose-jwt from 10.9.1 to 10.11.1
* [ARTEMIS-6269](https://issues.apache.org/jira/browse/ARTEMIS-6269) - Bump org.apache:apache from 39 to 40
* [ARTEMIS-6272](https://issues.apache.org/jira/browse/ARTEMIS-6272) - Bump com.github.ben-manes.caffeine:caffeine from 3.2.4 to 3.3.1
* [ARTEMIS-6273](https://issues.apache.org/jira/browse/ARTEMIS-6273) - Bump mockito.version from 5.23.0 to 5.25.0
* [ARTEMIS-6274](https://issues.apache.org/jira/browse/ARTEMIS-6274) - Bump karaf.version from 4.4.11 to 4.5.0
* [ARTEMIS-6279](https://issues.apache.org/jira/browse/ARTEMIS-6279) - Bump org.apache.commons:commons-lang3 from 3.20.0 to 3.22.0
* [ARTEMIS-6282](https://issues.apache.org/jira/browse/ARTEMIS-6282) - Bump plugin.components.maven.version from 3.9.16 to 3.10.3
* [ARTEMIS-6290](https://issues.apache.org/jira/browse/ARTEMIS-6290) - Bump org.snakeyaml:snakeyaml-engine from 3.1.1 to 3.2
* [ARTEMIS-6300](https://issues.apache.org/jira/browse/ARTEMIS-6300) - Bump org.postgresql:postgresql from 42.7.13 to 42.7.15
* [ARTEMIS-6301](https://issues.apache.org/jira/browse/ARTEMIS-6301) - Bump org.apache.qpid:protonj2-test-driver from 1.3.0 to 1.6.0
* [ARTEMIS-6302](https://issues.apache.org/jira/browse/ARTEMIS-6302) - Bump org.jboss.shrinkwrap:shrinkwrap-api from 1.2.6 to 2.0.1.Final
* [ARTEMIS-6303](https://issues.apache.org/jira/browse/ARTEMIS-6303) - Bump commons-codec:commons-codec from 1.22.1 to 1.23.0
* [ARTEMIS-6310](https://issues.apache.org/jira/browse/ARTEMIS-6310) - Bump org.apache.johnzon:johnzon-core from 1.3.0 to 1.3.1
* [ARTEMIS-6322](https://issues.apache.org/jira/browse/ARTEMIS-6322) - Bump com.google.errorprone:error_prone_core from 2.50.0 to 2.53.0
* [ARTEMIS-6323](https://issues.apache.org/jira/browse/ARTEMIS-6323) - Bump byteman.version from 4.0.27 to 4.0.28.1
* [ARTEMIS-6338](https://issues.apache.org/jira/browse/ARTEMIS-6338) - Bump version.org.jacoco from 0.8.15 to 0.8.16
* [ARTEMIS-6339](https://issues.apache.org/jira/browse/ARTEMIS-6339) - Bump version.org.jacoco.plugin from 0.8.15 to 0.8.16
* [ARTEMIS-6411](https://issues.apache.org/jira/browse/ARTEMIS-6411) - Bump com.google.cloud.tools:jib-maven-plugin from 3.5.2 to 3.5.4
* [ARTEMIS-6426](https://issues.apache.org/jira/browse/ARTEMIS-6426) - Upgrade Artemis Native to 3.0.0