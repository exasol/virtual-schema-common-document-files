# Virtual Schema for Document Data in Files 10.0.2, released 2026-12-22

Code name: Fix Vulnerabilities in Dependencies

## Summary

This update fix security findings in compression and test dependencies.

## Security

* #242: Fixed CVE-2026-150713 (sequence producer use-after-free) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile`.
* #243: Fixed CVE-2026-150714 (dictionary buffer race and out-of-bounds read) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile`.
* #244: Fixed CVE-2026-150715 (native handle leak) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile`.
* #245: Fixed CVE-2026-150716 (compression dictionary use-after-free) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile`.
* #241: Fixed CVE-2026-137408 (JSON number parsing resource exhaustion) in dependency `org.eclipse.yasson:yasson:jar:3.0.5:test`.
* #239: Fixed CVE-2026-119078 (misleading key derivation documentation) in dependency `commons-codec:commons-codec:jar:1.19.0:test`.

## Dependency Updates

### Compile Dependency Updates

* Updated `com.exasol:parquet-io-java:2.1.2` to `2.1.3`
* Updated `de.siegmar:fastcsv:4.4.0` to `4.4.1`

### Test Dependency Updates

* Updated `com.exasol:hamcrest-resultset-matcher:1.7.4` to `1.7.6`
* Updated `com.exasol:udf-debugging-java:0.6.22` to `1.0.0`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Added `com.diffplug.spotless:spotless-maven-plugin:3.12.0`
* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.1` to `5.9.0`
* Updated `io.github.git-commit-id:git-commit-id-maven-plugin:10.0.1` to `10.0.2`
* Added `org.apache.maven.plugins:maven-dependency-plugin:3.11.0`
* Updated `org.apache.maven.plugins:maven-enforcer-plugin:3.6.3` to `3.7.0`
* Updated `org.apache.maven.plugins:maven-failsafe-plugin:3.6.0` to `3.6.1`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.codehaus.mojo:build-helper-maven-plugin:3.6.2` to `3.9.0`
* Updated `org.codehaus.mojo:flatten-maven-plugin:1.8.0` to `1.10.1`
* Updated `org.codehaus.mojo:versions-maven-plugin:2.23.0` to `2.26.0`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
* Updated `org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211` to `5.9.0.7382`
