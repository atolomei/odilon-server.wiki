Welcome to the Odilon Server wiki!

Odilon is an Open Source Object Storage that runs on standard hardware ([Odilon project website](https://odilon.io/)).

It is small and easy to integrate (the whole server is one binary executable), offers encryption, data protection and fault tolerance (software RAID and Erasure Codes) and detection of silent data degradation. Odilon also supports version control and master - standby replication over the Internet.

![spring-gaede65182_1280](https://github.com/atolomei/odilon-server/assets/29349757/f1c6f491-9d1f-4e4d-af87-f7e57713542a)

<h2>Main features</h2>
				<p>
				<ul>
				<li> Scalable Object Storage on commodity disks</li>
				<li>Single binary, does not need a database or other external software</li>
    				<li>It has a simple single-level folder structure similar to the Bucket/Object model of <a href="https://aws.amazon.com/s3 /" target="_blank">Amazon S3</a></li>					
				<li> Runs on Linux and Windows</li>				
				<li> SDK Java 11+ for client applications</li >
				<li> HTTP/S for client server communication</li>
				<li>License <a href="https://www.apache.org/licenses/LICENSE-2.0" target="_blank">Open Source Apache 2</a>. It can be used for Open Source and commercial projects </li>
				<li>Encryption <i>at rest</i> (<a href="https://es.wikipedia.org/wiki/Advanced_Encryption_Standard" target="_blank">AES GCM-SIV</a>) </li>
				<li>Simple operation. Adding new disks requires one line in the config file, and an <i>async process</i> sets up disks and replicata data in background</li>
				<li>Data replication using <a href="https://en.wikipedia.org/wiki/Erasure_code" target="_blank">Erasure Coding</a> and <a href="https://en.wikipedia.org/wiki/RAID" target="_blank">software RAID</a>. Tolerates full disk failures</li>
				<li>Data immutability. Odilon supports two storage modes that protect data from deletion, whether accidental or intentional: Read Only and <a href="https://en.wikipedia.org/wiki/Write_once_read_many" target="_blank">WORM</a> (Write Once Read Many)
				<li>Master - Standby architecture with async replication over the web, for disaster recovery, high availability, archival, ransomware recovery</li>
				<li>Version Control</b></li>
				<li>Integration with Key Management Server <a href="https://www.vaultproject.io/" target="_blank">Hashicorp Vault</a> </li>
				<li>Disk monitoring for silent and slow data degradation detection (<a href="https://en.wikipedia.org/wiki/Data_degradation" target="_blank" >bit rot detection</a>)</li>
				<li> Developed in Java, the server requires Java 17+ (uses <a href="https://spring.io/projects/spring-boot">Spring Boot</a>, <a href="https://square.github.io/okhttp/">OkHttp</a>, <a href="https://github.com/FasterXML/jackson">Jackson</a>, <a href="https://github.com/ben-manes/caffeine">Caffeine</a>, <a href="https://metrics.dropwizard.io/4.2.0/">Metrics</a>, among others) </li>
				</ul>
				</p>



## Installation and Configuration
[Windows. Installation](https://github.com/atolomei/odilon-server/wiki/1.-Windows.-Installation,-Configuration-and-Operation)

[Linux installation](https://github.com/atolomei/odilon-server/wiki/2.-Linux.-Installation,-Configuration-and-Operation)

[Encryption](https://github.com/atolomei/odilon-server/wiki/3.-Encryption)

[Version Control](https://github.com/atolomei/odilon-server/wiki/4.-Version-Control)

[HTTPS](https://github.com/atolomei/odilon-server/wiki/5.-Configuring-HTTPS)

[Master Standby replication](https://github.com/atolomei/odilon-server/wiki/6.-Master-%E2%80%90-Standby-replication)


## Software design and development

[Java development](https://github.com/atolomei/odilon-server/wiki/8.-Java-Development)

[Software architecture](https://github.com/atolomei/odilon-server/wiki/7.-Software-Architecture)

[Odilon Java SDK Javadoc](https://odilon.io/javadoc/index.html)

