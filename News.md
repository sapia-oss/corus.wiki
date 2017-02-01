**2017-01-31: Corus 5.1.4 Released**
* Stabilization of cluster management in bad network conditions (cloud)

**2016-11-06: Corus 5.1.2 Released**
* Pre-deploy script now optional in the context of repo client nodes.
* Fix ripple restart was not taking into account process timestamp.

**2016-11-05: Corus 5.1.1 Released**
* Process execution now disabled by default on repo server nodes.
* Packaged script execution now enabled by default on repo client nodes.

**2016-10-30: Corus 5.1 Released**
* Improved cascading protocol: clustered deployment now only involves targeted nodes (no untargeted nodes serving as transmission nodes anymore). Speeds up deployment over larger clusters significantly. 
* Improved repo server/client integration: deployment requests are buffered to give time to client to manifest themselves and give a change to the cascading mechanism to kick in.
* Fix infinite blocking on socket.connect(addr, timeout) in AWS (in the context of elastic instances), despite timeout > 0. Connection now being attempted in a separate thread.
* Added auto-broadcast to prevent split brain situations: solitary nodes will start broadcasting their presence every 30 seconds by default.

**2016-06-17: Corus 5.0.5 Released**
* Fix memory leak issue with the internal task logging system

**2016-05-23: Corus 5.0.4 Released**
* Fix issue with ``match`` command when executed in post-deploy script
* Fix ``kill`` command that was not blocking with the option -w

**2016-05-03: Corus 5.0.3 Released**
* Added http content chunking to fix deployment issue with large files

**2016-02-21: Corus 5.0 Released**
* Docker integration: Corus distribution/process abstraction mapped to Docker images/containers. Allows using Corus for managing distributed Docker daemons, and their corresponding images/containers.
* NUMA integration: automatic load-balancing of started processes over available NUMA nodes.
* Corus clustering protocol now built on Gossip approach: way simpler, way more robust.
* Audit support: a separate audit log file is created under $CORUS_HOME/logs
* Corus interop protocol wire format now uses protobuf by default (instead of SOAP).
* New Chef Cookbook uploaded to Chef Supermarket.
* Process health-check now includes using diagnostic functionality.
* Corus Guide ported from PDF to HTML (available on Corus website).
* Corus IOP client classes/interfaces modified to be independent of wire format (introduction of Protobuf as a wire format forced this change).

**2015-09-17: Corus 4.8 Released**
* Diagnostic API: the idea is to leverage Corus in order to perform post-deployment health-check of processes (and later on during their lifetime).
  * Early failure detection through probing locally running processes after startup (see here for a hint about how that’s done);
  * scanning of Corus' internal task manager log, for detecting deployment errors and minimizing the time required to reach a diagnostic;
  * probing of internal components to make sure concurrent activity that may impact diagnostic is taken into account (deployments are given time to complete, processes are given time to start, etc.);
  * clients need connecting with only a single Corus node in order to obtain cluster-wide diagnostic data;
  * diagnostic outcome for a whole cluster reduced to a single HTTP status code (without hiding underlying details), allowing for simple client-side logic and quick integration into existing CI/CD infrastructure.
  * Automatic diagnostic supported for some operations (deploy, rollback, etc.): this leverages the diagnostic functionality above as part of the operations supporting the functionality.
* Support for logical partitioning of clusters, to allow targeting subsets of a cluster, potentially determined through tag inclusion/exclusion filters.
* Some other goodies:
  * Error tolerance: support tolerating errors up to a certain number of them when deploying, in order to avoid prematurely aborting deployments.
  * Asynchronous execution of certain operations, with completion polling (see here for details).

**2015-03-22: Corus 4.6.4 Released**
* New Features:
  * Support (CLI + API) for listing and killing/restarting/suspending processes using port range patterns.
    * ``kill -pr http:*, kill -pr http:8100, ps -pr http:*``, etc.
  * Support for per-process timeout configured in corus.xml (e.g.: <process pollTimeout="120" ...>). This acts as override for value specified in corus.properties (i.e.: corus.process.timeout). 

**2015-03-16: Corus 4.6 Released**
* New Features:
  * Packaged deployment script support (deployment scripts executed on the server-side: pre-deploy, post-deploy, rollback)
  * Improved clustering protocol: heartbeat response relayed by spanning tree nodes
  * Archiving/unarchiving support (allows saving state in the advent of rollback)
  * Consul integration. See https://consul.io/
  * Added file download to Corus web UI (https://github.com/sapia-oss/corus/issues/11)
  * Added rollback command
  * Added REST API support for new functionality (archive/unarchive, rollback)
* Bug fixes:
  * Added support for -clear option for conf add -t (https://github.com/sapia-oss/corus/issues/18)
  * Added support for -f option for conf add -p (https://github.com/sapia-oss/corus/issues/17) 
  * Fixed issue with process properties containing space (https://github.com/sapia-oss/corus/issues/12)

**2015-02-15: Corus 4.5.3 Released**
* Fixed bug where Content-Length was not set properly on REST responses, causing issues with certain clients.

**2015-02-09: Corus 4.5.2 Released**
* Added publishing of REST resources under SSL only (configurable, deactivated by default) - see the [doc](http://www.sapia-oss.org/projects/corus/rest.html#SSL-enforcing).
* Added optional enforcement of authentication for all REST resources (disabled by default).
* Now sending kill -15 signal to process when it does not "seem" to response to softkill from Corus. The ultimate kill when all attempts have failed will still be kill -9.
* Fixed issue #7 (security glitch).
* Fixed issue #5 (sorting of files in Corus web console).

**2015-01-22: Corus 4.5.1 Released**
* Bug fixes related to empty value properties and retry attempts for killing processes 

**2015-01-18: Corus 4.5 Released**
* Rest API
* Authentication / Authorization (for write/execute/deploy operations on REST API)
* Role management
  * Application key management
  * SSL support 
* Dynamic domain change (CLI: cluster domain new_domain)
* Dynamic repository role change (CLI: cluster repo new_role)
* New 'alias' command
* Added support for property categories (conf add -p ... -c my_category)
* Improved variable interpolation
* Added support for using env. variables in corus.xml
* Process properties kept in Corus (conf add -p...) that contain variables will be interpolated prior to JVM launch.
* Added 'conf load' command: loads properties kept on the Corus server into the CLI, for variable interpolation on the client side (this means properties kept in Corus can be used for variable interpolation within client-side scripts. See the 'script', 'match' and 'ripple' commands). 
* 'undeploy' command now supports up to a certain number of distributions that should be kept as backups - in case of rollback (CLI example: undeploy all -backup 1).
* Added support for ".profile.corus" that can optionally be stored under HOME/.corus. This allows adding commands to be executed at each CLI startup.
* Bug Fixes
  * Switched back process stdout and stderr redirection to non-rolling file implementation (to workaround Tomcat-related glitch that leaves rolling files empty) 
    
**2015-01-08: Corus 4.4.3 Released**
* Fixed issue related to SVN to Git migration 

**2015-01-07: Corus 4.4.2 Released** 
* Fixed issue with Java 8 integration 

**2014-11-16: Corus 4.3**
* Improved clustering protocol
* Added documentation for ‘port release’ (command existed, but was undocumented)
* Removed dependency on JDBM library (used for Corus DB) given observed glitches with persistence (JDBM is a +10 years-old library which had not been updated since). Switched to MapDB.
* Added automatic pull from repo clients when reconnection to Avis is detected (scenario: if Avis is down when a repo client is started, the client will sync with repo servers when Avis comes back up). 
  
**2014-10-21: Corus 4.3 Released**
* Added 'match' command to Corus CLI 

**2014-09-09: Corus 4.2.4 Released**
* Fixed bug: sym links would not be correctly displayed under Windows in Corus console's file system view 
 
**2014-09-05: Corus 4.2.3 Released**
* Added support for resolving environment variables in corus.xml
* Now passing corus.server.host.name system property to launched processes 

**2014-08-14: Corus 4.2.2 Released**
* Fixed bug on exec -e -cluster where -cluster option would not be recognized
* Fixed  Issue #17  (single host info display through 'host' command) 

**2014-08-05: Corus 4.2.1 Released** 
* Fixed option validation for exec command ( Issue #18 )
* Fixed bug where process would remain in 'restarting' queue forever upon an error occurring at process restart.
* Added ps -clean command. 
  
**2014-08-03: Corus 4.2 Released**
* Added support for setting display width (example: coruscli -w 150). Auto-detection is attempted and display takes whole width of terminal by default ( Issue #14 ).
* Added output sorting (introduced 'sort' command, which allows specifying the order in which the other commands present their info - ls, ps, hosts, etc.)
* Added command-line option validation ( Issue #16 )
* Improved usage under Windows: full Win 64-bit support added. Now uses SIGAR to interact with processes natively.
* Misc bug fixes:
  * Issue #9 ,  Issue #13 : added timestamps in stdout logs.
  * Issue #11 : Connection to Corus can now be made by specifying host name (would only support IP address).
  * Issue #12 : fixed config pull (additional Ubik-related properties would automatically be added, which proved more confusing than helpful). 

**2014-02-01: Corus 4.1.2 Released**
* Added preExec element in Corus descriptor: allows executing Corus CLI commands at Corus instance prior to process being executed.
* Added "conf merge" command in CLI.
* Added support for connection retry when Avis router is down (either at Corus startup or after).
* Fixed concurrency bug in Purgatory (Ubik framework). 

**2013-11-20: Corus 4.1.1 Released**
* Fixed bug in "ripple" command.
* -c option in Corus CLI now properly handles embedded options. 
    

**2013-10-27: Corus 4.1 Released**
* Added support for "ripple" command: allows targeted clustered command execution over N cluster nodes at a time. This means controlled degradation when redeploying over cluster nodes in production.
* Cloud integration: "user-data" support. Allows passing in startup configuration (properties, tags) to instances in the Cloud.
* Misc impprovements:
  * 'http check' command (for checking http endpoint status as part of deployment).
  * 'conf ls' command now supports wildcards.
  * 'resync' command for forcing cluster resync. 

**2013-05-26: Corus 4.0 Released**
* Repository functionality: Some Corus nodes act as repository servers, while others act as repository clients: upon startup, repo clients automatically synchronize their state with repo servers in their domain.
* Added support for deployment and execution shell scripts on Corus nodes.
* Added support for deployment of arbitrary files (making Corus nodes act as file repository).
* Fixed bug in resume command of Corus command-line interface.
 
**2012-09-27: Corus 3.0 Released** 
* Email alerts, 
* Property includes, 
* Built upon Sapia's Ubik 3.0.

**2011-10-18: New Corus release 2.1.3**
* Tomcat integration 
* Fix for using Corus with multiple NIC

**2011-01-30: New Sapia OSS web site, featuring new Corus 2.0 release**

**2009-10-21: New Corus release (1.3.6)** 
