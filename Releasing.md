## Prerequisites
* Credentials to [Sonatype](https://oss.sonatype.org)
* Generated GnuPG signing key as described in [sonatype documentation](http://central.sonatype.org/pages/working-with-pgp-signatures.html)

## Procedure
1. Ensure you have correctly set `$GRADLE_USER_HOME/gradle.properties`
```properties
ossUser=smarteon # sonatype username
ossPass=... # sonatype password
signing.keyId=... # private key ID
signing.password=... # private key password
signing.secretKeyRingFile=... # path to the keyring
```
2. Run `./gradlew release` (use java 11 since we want to allow this library be binary compatible with 11)
3. Go to [Sonatype nexus](https://oss.sonatype.org) and follow the [promotion procedure](http://central.sonatype.org/pages/releasing-the-deployment.html)
4. Publish the [release](https://github.com/Smarteon/loxone-java/releases) in github