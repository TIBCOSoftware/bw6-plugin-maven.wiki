# Release Notes

Release notes for every published version of the TIBCO BusinessWorks™ 6.x Maven Plugin, newest first.
Since 2.0.0 the plugin is published to [Maven Central](https://mvnrepository.com/artifact/com.tibco.plugins/bw6-maven-plugin). Since 2.9.0 it also ships out of the box with TIBCO BusinessWorks and BWCE.
To see which plugin version goes with which BW / BWCE release, check the [BW Release Compatibility Guide](https://github.com/TIBCOSoftware/bw6-plugin-maven/wiki/BW-Release-Compatibility-Guide).

```xml
<plugin>
    <groupId>com.tibco.plugins</groupId>
    <artifactId>bw6-maven-plugin</artifactId>
    <version>2.11.4</version>
    <extensions>true</extensions>
</plugin>
```

## At a glance

| Version | Aligned with | Feature highlight |
|---|---|---|
| [2.11.4](#v-2114) | BW 6.12.0 HF04 | **Standards-compliant MANIFEST.MF** (72-byte line folding), hardened `bwdeploy`, last deployment date |
| [2.11.3](#v-2113) | BW 6.12.0 HF03 | Correct dependency versions in the application EAR manifest; CVE fixes |
| [2.11.2](#v-2112) | BW 6.12.0 HF02 | **Skip test execution**, Maven 3.9.12 support, `bwdesign` log levels |
| [2.11.1](#v-2111) | BW 6.12.0 HF01 | **EULA field** for platform POM generation, faster `bwdesign` in Docker |
| [2.11.0](#v-2110) | BW 6.12.0 | **Unit tests in Shared Modules**, start/stop application goal, deploy to AppSpace and Platform |
| [2.10.6](#v-2106) | BW 6.11.0 hotfix | Publishing moved to the Sonatype Central Portal |
| [2.10.5](#v-2105) | BW 6.11.0 HF05 | Fixed application start failure when deploying with an external profile |
| [2.10.4](#v-2104) | BW 6.11.0 HF04 / BWCE 2.10.0 HF04 | **Binary Shared Module build**, fail the build when `bwdesign` fails |
| [2.10.3](#v-2103) | BW 6.11.0 | **New `bwdeploy` goal** (AppSpace and Platform), **Helm-based push to Platform** |
| [2.10.2](#v-2102) | BW 6.11.0 HF02 / BWCE 2.10.0 HF02 | **Mock Module / Process properties** in unit tests |
| [2.10.1](#v-2101) | BW 6.11.0 HF01 / BWCE 2.10.0 HF01 | **Helm deployment** from Studio, **Test Run vs Success vs Failure** summary |
| [2.10.0](#v-2100) | BW 6.11.0 / BWCE 2.10.0 | **Java 17** runtime, improved BWCE deployment |
| [2.9.15](#v-2915) | BW 6.10.0 HF02 / BWCE 2.9.2 | Version qualifier fix |
| [2.9.14](#v-2914) | BW 6.10.0 HF02 / BWCE 2.9.2 | Local repository handling fix |
| [2.9.11](#v-2911) | BW 6.10.0 HF02 / BWCE 2.9.2 | Manifest and POM capability versions kept in sync, GPG signing |
| [2.9.9](#v-299) | BW 6.10.0 HF02 / BWCE 2.9.2 | **Fail the build on skipped tests**, precise assertion failure details, Java 17 site goal |
| [2.9.8](#v-298) | BW 6.10.0 / BWCE 2.9.0 | **Deploy to TIBCO Platform**, `manifest.json` from EAR, two versions of one app on an AppNode |
| [2.9.7](#v-297) | BW 6.9.1 HF01 / BWCE 2.8.3 | Coverage report built from engine audit events |
| [2.9.6](#v-296) | BW 6.9.1 / BWCE 2.8.2 | **Mocking for the Confirm activity**, JAR dependencies without MANIFEST.MF |
| [2.9.5](#v-295) | BW 6.9.0 HF01 / BWCE 2.8.1 | **Transitive dependency resolution**, OS-independent mock file paths |
| [2.9.4](#v-294) | BW 6.9.0 / BWCE 2.8.0 | **Deploy one EAR several times with different profiles** |
| [2.9.3](#v-293) | BW 6.8.1 HF01 / BWCE 2.7.3 | Same code as 2.9.2 |
| [2.9.2](#v-292) | BW 6.8.1 / BWCE 2.7.2 | **Assertions on activities inside a group** |
| [2.9.1](#v-291) | BW 6.8.0 HF01 / BWCE 2.7.1 | **Binary Custom XPath Function projects** |
| [2.9.0](#v-290) | BW 6.8.0 / BWCE 2.7.0 | **Java 11**, ships with BW, **mock Service Bindings**, Main Process coverage |
| [2.8.1](#v-281) | | Generate POM for TIBCO Cloud, `bwtest` VM arguments, deploy without auto start |
| [2.8.0](#v-280) | | **Start-activity mock input from XML**, external URL for deployment config |
| [2.7.1](#v-271) | | **Unit testing with Shared Modules**, create domain/AppSpace/AppNode from properties |
| [2.7.0](#v-270) | | **Select test cases** for the `test` goal, `bwdesign` utility goal |
| [2.6.0](#v-260) | | **Mock exceptions (faults)** for activities |
| [2.5.0](#v-250) | | Relative paths for mock files and Gold Input files |
| [2.4.0](#v-240) | | **Activity assertion mode** |
| [2.3.1](#v-231) | | Unit testing for plugin projects, Engine Debug Port in POM wizard |
| [2.3.0](#v-230) | | Enable/disable mocks, multiple sub-processes per test file |
| [2.2.0](#v-220) | | **Mocking for BW activities** |
| [2.1.1](#v-211) | | POM generation fixes |
| [2.1.0](#v-210) | | **Deploy-only goal**, deploy with a specific config file, Docker base image auto pull |
| [2.0.2](#v-202) | | POM generation and PCF fixes |
| [2.0.1](#v-201) | BW 6.5.0 / BWCE 2.4.0 | Shared Module POM and coverage fixes |
| [2.0.0](#v-200) | BW 6.5.0 / BWCE 2.4.0 | **Maven Central**, **Unit Testing and Process Coverage** |
| [1.3.1](#v-131) | | Blank POM fix |
| [1.3.0](#v-130) | | **Shared Modules as Maven dependencies**, process diagrams in EAR |
| [1.2.2](#v-122) | | Full Maven versioning |
| [1.2.1](#v-121) | | Deployment fix |
| [1.2.0](#v-120) | | Remote install, POM profiles, secured BWAgent |

---

## V-2.11.4
Aligned with BW 6.12.0 HF04.
### Feature highlights
* **Standards-compliant `MANIFEST.MF` generation**: JAR and EAR manifests fold lines at the 72-byte limit in the JAR File Specification. This fixes `Unable to read manifest file (line too long)` in the `jar` goal (AMBW-58347).
* **Last Deployment Date** is supported, and Admin/TEA responses are handled in a forward-compatible way (AMBW-55488).
* **Hardened `bwdeploy` goal**: multilevel Shared Modules resolve correctly, Shared Modules keep their OSGi-versioned file name in the EAR, and modules are matched by `Bundle-SymbolicName` as well as `artifactId`.
* The `deploy` lifecycle phase now runs only `maven-deploy-plugin:deploy`. The legacy `bwdeployold` goal no longer runs automatically (BWCE-10380).
* More detailed logging for the `bwdesign` utility commands (BWCE-11003).
### Bug fixes
* `Bundle-Version` was corrupted by Eclipse PDE rename refactoring. The workspace manifest is now written unfolded (AMBW-55624).
* Projects that failed with `Failed to parse MANIFEST.MF for project` can now be read.
* Plain third-party libraries on the `Bundle-ClassPath` are no longer advertised as `com.tibco.bw.module` requirements by the `install` goal (AMBW-57901).
* Fixed an NPE in `bwdeploy` on unresolved dependency artifacts.
* **Security:** CVE-2025-48734 fixed by moving the transitive `commons-beanutils` to 1.11.0 (AMBW-58028).

## V-2.11.3
Aligned with BW 6.12.0 HF03.
### Bug fixes
* The dependency versions in the application EAR manifest are now correct (BWCE-10999).
* **Security:** CVE fixes for `jdom` and `jackson-core` (AMBW-55964, AMBW-55958).

## V-2.11.2
Aligned with BW 6.12.0 HF02.
### Feature highlights
* **Skip test execution** (AMBW-55244).
* **Apache Maven 3.9.12** support (AMBW-54942).
* **Log levels for the `bwdesign` validate commands** (BWCE-10974).
### Bug fixes
* Fixed a missing Require-Capability in the generated manifest (AMBW-54664).
* **Security:** CVE fixes for `maven-plugin-api` and `plexus-utils` (AMBW-55592, AMBW-55543).

## V-2.11.1
Aligned with BW 6.12.0 HF01.
### Feature highlights
* **EULA is a mandatory field** when you generate a POM for a TIBCO Platform application (AMBW-52729).
* **Faster `bwdesign`** when it runs inside a Docker container (BWCE-9878).
* The `ss` (timestamp) segment is supported in JAR names (AMBW-53582).
* The `/bwut` servlet is enabled in the runtime JVM that `mvn test` starts (`-Dbw.mavenTesting.enabled=true`).
### Bug fixes
* The EAR manifest's Require-Capability is updated correctly when the version has a qualifier (BWCE-10373).
* A Binary Shared Module installed with `bwexport` no longer shows a literal `${Timestamp}` in its POM (AMBW-54074).
* Removed the misleading `pom.xml not found` log when you build a Binary Shared Module (BWCE-10123).
* Push to cloud works with TIBCO Platform 1.12.0 (BWCE-10267).

## V-2.11.0
Aligned with BW 6.12.0.
### Feature highlights
* **Create and run unit tests in a Shared Module** without creating an application (BWCE-9098).
* **New goal to start and stop an application** after deployment, with logs that show each step (AMBW-51174, AMBW-52880).
* **New BW-specific goal that deploys to AppSpace and Platform**, and **push to Platform with Helm charts** (BWCE-8996, BWCE-9212).
* **Choose which tests go into the application EAR**: test process files can be excluded (BWCE-8361).
* Maven support for custom JDBC plugins.
* Assertions on Input Mappings as well as Output Mappings.
* Skip tests from the Test Suite configuration.
* Result logs with a clear Test Run vs Success vs Failure summary.
* Cleaner console output during Maven goals (AMBW-47325, AMBW-52050, BWCE-8692).
* Eclipse 4.30 platform upgrade (AMBW-53114).
### Bug fixes
* The `install` goal no longer fails on missing values (AMBW-46471, AMBW-52615).
* Unit test input and expected values are no longer shown in the wrong order (BWCE-8847).
* `metadata.xml` is no longer listed in the manifest, and its technology version is updated (BWCE-9373, BWCE-9556, BWCE-9709).
* Fixed `cannot initialize JSSE security` when you run the `test` goal on a Binary Shared Module (BWCE-9893).
* Fixed AppSpace deploy-option errors when the parent was built with Platform deploy options (BWCE-9343).
* Fixed an exception in the Push to Platform wizard (BWCE-9202).

## V-2.10.6
Aligned with a BW 6.11.0 hotfix.
* Publishing moved from OSSRH to the Sonatype Central Portal.

## V-2.10.5
Aligned with BW 6.11.0 HF05.
### Bug fixes
* An application deployed with an external profile now starts (AMBW-54947).

## V-2.10.4
Aligned with BW 6.11.0 HF04 / BWCE 2.10.0 HF04.
### Feature highlights
* **Build Binary Shared Modules with Maven** (BWCE-8881).
* **The Maven goal fails when the `bwdesign` utility command fails** (BWCE-9959).
* The `ss` (timestamp) segment is supported in the JAR qualifier version (AMBW-53250).
### Bug fixes
* The Require-Capability in the manifest is updated correctly (BWCE-10673).
* An application deployed with an external profile now starts (AMBW-54896).
* Fixed `cannot initialize JSSE security` and the `pom.xml not found` log for Binary Shared Modules (BWCE-9892, BWCE-10026).

## V-2.10.3
Aligned with BW 6.11.0.
### Feature highlights
* **New BW-specific `bwdeploy` goal** that builds the EAR and deploys it to AppSpace and Platform (BWCE-8882).
* **Push the application to the Platform with Helm charts** (BWCE-9211).
### Bug fixes
* Fixed an exception in the Push to Platform wizard (BWCE-9201).

## V-2.10.2
Aligned with BW 6.11.0 HF02 / BWCE 2.10.0 HF02.
### Feature highlights
* **Mock Module Properties and Process Properties in unit tests**, read from the `.bwt` file (BWCE-7655).
### Bug fixes
* BWCE-8825, BWCE-8844.

## V-2.10.1
Aligned with BW 6.11.0 HF01 / BWCE 2.10.0 HF01.
### Feature highlights
* **Helm deployment from Studio through Maven** (BWCE-8234).
* **Test Run vs Success vs Failure** summary, plus a detailed log per test suite (BWCE-7961, AMBW-52039).
* **Skip a test suite** (BWCE-8520).
* `install` and `deploy` now do only what their lifecycle phases say. `install` no longer deploys to TIBCO Platform, it only installs packages into the Maven repository (AMBW-51175, BWCE-7957).
### Bug fixes
* Deploying an application outside the data plane namespace now works (BWCE-8536).
* Fixed wrong error validation for Helm deployment from Studio (BWCE-8723).
* Activities without output are no longer mocked, and the skipped count is correct.

## V-2.10.0
Aligned with BW 6.11.0 / BWCE 2.10.0.
### Feature highlights
* **Java 17** in the environment-specific properties.
* Improved BWCE deployment (AMBW-50855).
* Unit test primitive assertions support the When condition (BWCE-6346).
### Bug fixes
* The `site` goal no longer fails with `NoSuchMethodError` (AMBW-51193).
* Fixed database errors when you run the Maven `test` goal (AMBW-51527).
* The Maven upgrade command that pushes an application from Studio to the Platform works again (AMBW-51606).

## V-2.9.15
Aligned with BW 6.10.0 HF02 / BWCE 2.9.2.
### Bug fixes
* The version qualifier is handled correctly.

## V-2.9.14
Aligned with BW 6.10.0 HF02 / BWCE 2.9.2.
### Bug fixes
* Fixed local Maven repository handling.

## V-2.9.11
Aligned with BW 6.10.0 HF02 / BWCE 2.9.2.
### Feature highlights
* The manifest and POM versions of the provided capability stay in sync (BWCE-10373).
* Artifacts are signed with GPG, and the CXF plugin is checked.

## V-2.9.9
Aligned with BW 6.10.0 HF02 / BWCE 2.9.2.
### Feature highlights
* **Optionally fail the Maven build when the test report has skipped tests** (AMBW-50500).
* **More precise failure details** for activity assertions on large, complex schemas (AMBW-41440).
* **The unit test view opens** when you run a unit test (AMBW-49782).
* Unit test primitive assertions support the When condition (BWCE-6346).
* Unit tests can run the whole application and validate JDBC and KeyStore resources used in sub-processes (BWCE-7514).
* Push to Platform uses the new Platform APIs, with base version validation (BWCE-7279).
### Bug fixes
* The `site` goal works on Java 17 and no longer leaves a `pid_` folder (AMBW-50313).
* Fixed `File not found` for test cases when a project is moved from Windows to Linux (AMBW-50288).
* The build fails when `DbaseImageTag` or `Dnamespace` has a wrong value (BWCE-6538).
* **Security:** CVE-2020-13936 in `velocity-1.7.jar` (AMBW-48423).

## V-2.9.8
Aligned with BW 6.10.0 / BW 6.10.0 HF01 / BWCE 2.9.0 / BWCE 2.9.1.
### Feature highlights
* **Deploy to TIBCO Platform with Maven**, including a chosen data plane (BWCE-6404).
* **Create `manifest.json` from the EAR file** (BWCE-5636).
* **Deploy two versions of the same application to the same TEA AppNode** (AMBW-47151).
* **Use `%JAVA_HOME%`** in the Maven plugin, for OpenJDK (AMBW-47955).
* Skip count for activities that appear in several branches when only one branch is asserted (AMBW-46991).
### Bug fixes
* The provided capability version in MANIFEST.MF now follows changes to `pom.xml` (BWCE-5671).
* The EAR includes External Custom XPath Functions when the application is created by module (BWCE-5285).
* Fixed the engine start failure and VM arguments for JDBC (DataDirect driver) projects (BWCE-6066, AMBW-49279).
* Fixed `IllegalArgumentException` when you run a test suite (AMBW-48696).
* Platform deployment no longer reports `BUILD SUCCESS` when it fails (BWCE-6463), uses the right profile (BWCE-6520) and deploys JMS applications (BWCE-6636).
* Fixed an NPE when you build the EAR with the HTTPS port property.

## V-2.9.7
Aligned with BW 6.9.1 HF01 / BWCE 2.8.3.
### Feature highlights
* **The code coverage report is built from engine audit events**, so it is more accurate. Activity names no longer show as N/A (BWCE-4938).
### Bug fixes
* Fixed `IllegalArgumentException` when you run a test suite (AMBW-48634).
* JAR dependencies without a MANIFEST.MF are handled (BWCE-5365).

## V-2.9.6
Aligned with BW 6.9.1 / BWCE 2.8.2.
### Feature highlights
* **Mocking support for the Confirm activity** (BWCE-5177).
* **JARs can be built with dependencies that have no MANIFEST.MF** ([#680](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/680), [#697](https://github.com/TIBCOSoftware/bw6-plugin-maven/pull/697), BWCE-5365).
### Bug fixes
* The unit test `bwcoverage` report is correct (BWCE-4938).
* **Security:** CVE-2022-41854 and CVE-2022-29599 (BWCE-5431).

## V-2.9.5
Aligned with BW 6.9.0 HF01 / BWCE 2.8.1.
### Feature highlights
* **Transitive dependencies are resolved** (AMBW-45951).
* **Mock file paths adapt to the operating system** (AMBW-45423).
### Bug fixes
* The `site` goal generates the right `bwtest` report (AMBW-45806).
* You can create a unit test or suite in a new folder under `Tests` (AMBW-47001).
* The error count for Maven test case failures is correct (AMBW-47511).
* Fixed `Failed to add modules to the Application` in the `install` goal when the application is created by module (AMBW-47659).
* The EAR includes External Custom XPath Functions (BWCE-4731).

## V-2.9.4
Aligned with BW 6.9.0 / BWCE 2.8.0.
### Feature highlights
* **Deploy the same EAR several times with different profiles or global variables** (AMBW-45791).
### Bug fixes
* Fixed `Failed to start BW Engine` when you run unit test projects (AMBW-46468).
* The profile in the generated `pom.xml` is updated after you deploy with an external or other profile (AMBW-46748).
* Fixed an NPE when you run the Maven samples on macOS (AMBW-46776).
* Fixed `ClassNotFoundException` when you run BW unit tests with Java projects (BWCE-4934).

## V-2.9.3
Aligned with BW 6.8.1 HF01 / BWCE 2.7.3. This version has the same plugin code as 2.9.2.

## V-2.9.2
Aligned with BW 6.8.1 / BWCE 2.7.2.
### Feature highlights
* **Assertions on activities inside a group** (AMBW-45306).
### Bug fixes
* AMBW-45786.

## V-2.9.1
Aligned with BW 6.8.0 HF01 / BWCE 2.7.1.
### Feature highlights
* **Binary project support for Custom XPath Function projects**.
### Bug fixes
* `build.properties` is added when the EAR is generated for CXF.

## V-2.9.0
Aligned with BW 6.8.0 / BWCE 2.7.0. **From this version on, the Maven Plugin ships out of the box with BW and BWCE.**
### Feature highlights
* **Java 11 support**.
* **Mocking support for Service Bindings**.
* **Execution and code coverage reports for the Main Process**.
* **Run unit tests on External Shared Modules** (Eclipse 4.19).
* A system variable to skip the SOAP binding.
* The Maven Studio feature is marked deprecated.
### Bug fixes
* Incorrect success count when several activities in the same process are under assertion.
* Activity output is empty when the test input is not a primitive type (AMBW-43583).
* `skipInitMainProcessActivities` did not work, and the results count was wrong when all tests fail.
* The coverage report showed the wrong percentage for Service Bindings. The Java location now works on macOS.
* Fixed an NPE when you pass a main module test suite with `-DrunESMTest=true`.
* TCI deployment: retries and delay were increased, applications without promoted properties now deploy, and intermittent `being updated concurrently` errors are fixed (AMBW-44622).

## V-2.8.1
### Enhancements:
* [#374](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/374) - Generate POM for an application with TIBCO Cloud as the deployment option
* [#563](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/563) - `bwtest`: pass VM arguments, like `surefire:test` argLine
* [#585](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/585) - Deploy the application without starting it
* [#579](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/579) - BW Design Utility goal changes for the Generate Manifest JSON command
### Bug Fixes:
* [#597](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/597) - NullPointerException when you generate a code coverage report for a sub-process that depends on an External Shared Module
* [#550](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/550) - Swagger port in an external property file

## V-2.8.0
### Enhancements:
* [#485](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/485) - **Mock Start activity input from an XML file**
* [#504](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/504) - Extra commands and arguments for the `bwdesign` utility goal, to export profile properties files
* [#523](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/523) - EAR upload folder path on TEA
* [#522](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/522) - External URL for `deploymentConfigFile`
* [#499](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/499) - `fabric8-maven-plugin` upgraded to 4.4.1
### Bug Fixes:
* [#502](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/502) - Better error reporting for manifest errors. `bwutdev.properties` is now optional.
* [#520](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/520) - `javax.ws.rs.ProcessingException: Error reading entity from input stream` in Jenkins builds
* [#525](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/525) - Skip backup for an external profile
* [#528](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/528) - Start the application on all AppNodes when you use an external profile

## V-2.7.1
### Enhancements:
* [#473](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/473) - **Unit Test Framework with Shared Modules**
* [#458](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/458) - **Create domain / AppSpace / AppNode from properties** when they do not exist
* [#262](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/262) - Swagger HTTP port as a Maven property
* [#466](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/466) - EAR file path support in `bwdeployer`
* [#481](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/481) - Improved BW Engine start
### Bug Fixes:
* [#253](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/253) - Building Workspace error when you import a Shared Module using pom.xml
* [#393](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/393), [#421](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/421), [#424](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/424) - Version property handling and major version updates
* [#465](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/465) - NPE when the Suite Name does not exist in the project
* [#472](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/472) - Running tests with a Gold File
* [#478](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/478) - Shared Module JAR files no longer embed their dependencies
* [#474](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/474) - `bwdesignUtility` goal on Linux
* [#399](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/399) - External profile referenced by a relative path

## V-2.7.0
### Enhancements:
* [#428](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/428) - **Select test cases** when you run the `test` goal
* [#446](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/446) - Results per test suite in the console and the BW Test Execution report
* [#437](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/437) - **Run the `bwdesign` utility from a Maven goal** to validate the BW project and generate process diagrams
* [#419](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/419) - Show the input and expected output in logs and reports when a test fails
### Bug Fixes:
* [#417](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/417) - The code coverage report shows the covered activity name
* [#453](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/453) - The reporting plugin version is updated when you regenerate the POM

## V-2.6.0
### Enhancements:
* [#379](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/379) - **Mock exceptions for activities**
### Bug Fixes:
* [#414](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/414) - Problem during deployment

## V-2.5.0
### Enhancements:
* [#391](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/391) - Relative paths for mock file locations
* [#402](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/402) - Relative path for the Gold Input File in activity assertions
### Bug Fixes:
* Security vulnerability fix

## V-2.4.0
### Enhancements:
* [#380](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/380) - **Assertion mode "Activity"**
### Bug Fixes:
* [#352](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/352) - Java class not found on the classpath (BW 6.5.1 + plugin 2.2)

## V-2.3.1
### Enhancements:
* [#335](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/335), [#338](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/338) - **Unit testing for plugin projects**
* [#343](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/343) - "Engine Debug Port" field in the POM Generation wizard
### Bug Fixes:
* [#356](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/356) - Unit tests did not run on BW 6.5.1 HF2
* [#337](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/337) - Failed to instantiate `com.tibco.bw.extensions.logback.BWCustomConverter`

## V-2.3.0
### Enhancements:
* [#320](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/320) - **Enable or disable the mocks added to activities**
* [#319](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/319) - Several sub-processes in one test file with mocking
* [#276](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/276) - Application archives folder for uploading the EAR to the domain

## V-2.2.0
### Enhancements:
* [#278](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/278) - **Mocking support for BW activities**
### Bug Fixes:
* [#252](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/252) - Unit tests hang on BW 6.5.0 HF4
* [#261](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/261) - NullPointerException in `BWTestMojo` when `skipTests` is not set

## V-2.1.1
### Bug Fixes:
* [#232](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/232) - "Non Readable Pom" error in the App Module
* [#217](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/217) - Deployment option shows 'NONE' for AppSpace projects
* [#234](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/234) - External Shared Module not imported after you search by Group ID
* [#218](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/218) - Missing title in the Generate POM wizard
* [#176](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/176) - Custom XPath JAR broke the EAR build
* The installation script supports silent install: `sh install.sh /opt/tibco`

## V-2.1.0
### Enhancements:
* [#38](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/38) - **Deploy-only goal** for BW6 applications
* [#188](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/188) - Deploy an EAR with a specific config file without building
* [#34](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/34) - Profiles in the Maven deployment command
* [#181](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/181) - Docker, Kubernetes and PCF properties from an external properties file in the preferences and POM wizard
* [#178](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/178) - Auto pull for the Docker base image
* [#198](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/198) - Regenerating the POM updates Group Id, Docker, PCF and Kubernetes fields
### Bug Fixes:
* [#201](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/201) - Current profile missing from the backup location

## V-2.0.2
### Bug Fixes:
* [#186](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/186) - Empty pom.xml in the project module
* [#2](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/2) - Generate POM dialog text not visible
* [#58](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/58) - Cannot find environment property file `docker-host-env-dev.properties`
* [#134](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/134) - Wrong `\` character when pom.xml is created on Windows
* [#200](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/200) - PCF application URL had the wrong domain

## V-2.0.1
Compatible with BW 6.5.0 and BWCE 2.4.0.
### Bug Fixes:
* [#179](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/179) - Shared Module POM could not be created from the POM Generation wizard
* [#183](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/183) - Wrong Process Coverage when the process has an Invoke activity

## V-2.0.0
Compatible with BW 6.5.0 and BWCE 2.4.0.
### New Features:
* [#111](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/111) - **Available on Maven Central**
* [#40](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/40) - **Unit Testing and Process Coverage** in BW and BWCE
* [#158](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/158) - Compatible with the One Studio feature
* [#39](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/39), [#112](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/112) - Upgraded Fabric8 library for OpenShift, Kubernetes and Docker
### Enhancements:
* [#157](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/157), [#100](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/100) - Default project Group Id from the Studio preference page
* [#145](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/145) - Default Docker Host URL from the Studio preference page
* [#14](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/14) - Dependencies with scope "provided" are left out of the EAR
### Bug Fixes:
* [#87](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/87) - Plugin did not work with Maven 3.5.x
* [#151](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/151) - Shared Modules were sometimes left out of the EAR

## V-1.3.1
### Bug Fixes:
* [#120](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/120), [#116](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/116) (partial)
* Blank POM file was generated when you clicked Cancel in the Maven configuration window
* Help content moved to this wiki

## V-1.3.0
### Enhancements:
* **Shared Modules as Maven dependencies** - EAR files are generated with Shared Module dependencies, and dependencies are registered and managed by BW core
* **Process diagrams in the EAR**
* Versioning support
### Bug Fixes:
* NPE when generating a POM for an External Shared Module
* NPE from the m2e plugin and when adding the provide-capability to a source project from its dependencies

## V-1.2.2
### Enhancements:
* [#75](https://github.com/TIBCOSoftware/bw6-plugin-maven/pull/75) - Update to support maven full versioning (without qualifier) 
* [#80](https://github.com/TIBCOSoftware/bw6-plugin-maven/pull/80) - Use manifest.mf from maven's $(project.basedir) instead of the 1st <packaging:module> in tibco.xml 
* [#85](https://github.com/TIBCOSoftware/bw6-plugin-maven/pull/85) - Add MojoExecutionException in case the deploy is not successful 

### Bug Fixes:
* [#64](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/64) - Problem with the new "Manifest Version update with maven version" feature 
* [#72](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/72) - Error installing on BW6.3.5 due to incorrect 
* [#84](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/84) - Exception propagation 


## V-1.2.1
### Bug Fixes:
* [#71](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/71) - During application deployment in BW6, getting Exception: com.tibco.bw.maven.plugin.admin.client.ClientException: null: TIBCO-BW-ADMIN-500000: null (500)


## V-1.2.0
### Enhancements:
* [#19](https://github.com/TIBCOSoftware/bw6-plugin-maven/pull/19) - Some improvements to get bwinstall process working on remote
    1. With these fixes, the plugin is now able to install the EAR on remote BW instances.
    2. Improved version numbers by fixing instances where a trailing '.' character was appended to version numbers.
* [#22](https://github.com/TIBCOSoftware/bw6-plugin-maven/pull/22) - Generate different profiles in pom file, Manifest Version update
    1. Generate different profiles in pom file.
    2. New functionality Manifest Version update with maven version.
    3. New functionality of backing up EAR before deployment.
* [#46](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/46) - Capability to provide agent username & password for secured BWAgent

### Bug Fixes:
* [#13](https://github.com/TIBCOSoftware/bw6-plugin-maven/issues/13) - Maven plugin for BW6.3 sets the application version of the Shared Module instead of the Application