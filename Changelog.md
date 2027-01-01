##GradleSqlCipher Change log

###Version history
### 0.7.0 2027-01
- Gradle 9.9.4
  - version used to build plugin
  - minimum Gradle version to use plugin is 9.6.0 or later
- openssl retire two obsoleted options no-ecdh and no-ecdsa with no-ec to support 4.1.0 and later.
  - Option no-ec has always also been specified so these two unsupported options were redundant anyway.
- Gradle publish plugin 2.2.1
- jgit 8.0.0.202612020050-r
- Kotlin 2.3.21
  - this version of kotlin requires Gradle 9.6.0 or later. Next release of plugin will use 2.4.21 which requires Gradle  9.9.0 or later to run safely  
- macosX64 and iosX64 build targets no longer valid, as Kotlin is dropping support for them since Apple has.
- OpenSSL 4.1.0 or later support
- Use the correct -mios-simulator-version-min compiler option on IOS simulator builds instead of the prior -miphoneos-version-min which lead to a bunch of incompatible sysroot warnings on simulator builds. This changes simulator builds for both OpenSSL and SqlCipher
- Added two console messages to show info about why a build task is being skipped by the plugin

### 0.6.0 2026-06
- Kotlin 2.3.20 (max supported for Gradle 9.5.1 plugins)
- Gradle 9.5.1
- Gradle libs.versions.toml
- openssl - retire two deprecated compile options; no-engine, no-ssl3
- --with-tempstore=always is now default, no longer use -DSQLITE_TEMP_STORE as a command line option for Sqlite. SqlCipher still requires it. Plugin ensures the two specs match.
  - add new keyword to dsl withTempStore with two valid string values; yes, always (default). SqlCipher does not support "no".
- On MacOS permission issues sometimes prevent output files from the build being copied to their destination directories. Can happen on all targets. So plugin now does a delete task of files in each destination target directory before copying. Deletes;*.a, *.pc, *.so, *.h, sqlite3 (no suffix)
- Gradle jvm toolchain in use.  Still using 21
- Unit test source updated

### 0.5.3 2025-08

- iosSimulatorArm64 support
  - openssl ios build script now uses openssl-specific exports to support cross-compiles for simulators; i.e. Arm64 simulator targets built on X64 Mac
  - sqlcipher now builds for iosSimulatorArm64
- ios build test now using sdk 18
- Kotlin 2.2.0

### 0.5.2 2025-07

- linuxArm64 support

### 0.5.1 2025-06
- These changes are fixes to the new 4.7.0 and later support in 0.5.0
- Linux builds of 4.7.0 and later now require libdl and libpthread during linking. So added linker options -ldl and -lpthread.

### 0.5.0 2025-06
- Gradle 8.14.1
- Kotlin 2.1.21
- com.gradle.plugin-publish 1.3.1
- org.eclipse.jgit:org.eclipse.jgit 7.3.0.202506031305-r
- Fixed a deprecated usage of gradle Project exec function that would break in Gradle 9.0
- Removed obsolete Idea classpath workaround from build.gradle.kts
- Start using the SqlCipher configure option --with-tempstore=yes instead of --enable-tempstore=yes on versions 4.7.0 and later
- Stop using deleted configure option --enable-static=yes on versions 4.7.0 and later
- Stop using deleted configure option --with-crypto-lib=none on versions 4.7.0 and later
- add new required compile options -DSQLITE_EXTRA_INIT=sqlcipher_extra_init and -DSQLITE_EXTRA_SHUTDOWN=sqlcipher_extra_shutdown. Shouldn't impact builds of older versions before these were added
- NOTE: SqlCipher changed the name of the libraries built by the make process from libsqlcipher to libsqlite3. So any .def files looking for libsqlcipher.a need to be changed to libsqlite3.a

### 0.4.0 2024-03

- Gradle 8.6
- Kotlin 1.9.22
- com.gradle.plugin-publish 1.2.1
- org.eclipse.jgit:org.eclipse.jgit 6.9.0.202403050737-r
- Add support for Macos arm64 architecture to both openssl and sqlcipher builds
- Plugin test script now updated to OpenSSL 3.2.1 and SqlCipher 4.5.6
- NOTE: macosArm64 target builds with no errors, but build has not been tested on Apple Mac M1 hardware.

### 0.3.5 2023-08

- For Gradle 9 compatibility, change all input properties of type "url" to String. String Property value must be valid for java.net.URL constructor
- Kotlin 1.8.21
- jgit 6.6.0.202305301015-r
- Java 17
- gradle plugin-publish plugin version 1.2.0 (note: this was not included in 0.3.5 Git tag in error)

### 0.3.4 2022-03

- Sqlcipher 4.5.1 and Android NDK 25.0.8151533 fails build due to missing `LOCAL_LDLIBS := -llog` line in make file
- Gradle 7.4.1

### 0.3.3 2022-01-20

- Bugfix: some host-specific tasks could attempt to run on wrong host OS.
- Bugfix: BuildType refactor regressed android builds by specifying wrong ABI literal
- Ios Sqlcipher compile now has bitcode enabled

### 0.3.2 2022-01-18

- Refactored BuildTypes strings to BuildType enum class
- Sqlcipher build task ahd configuration now supports optional copy operation of compiled targets from the targets subdirectory of the build folder to anywhere else. A configurable function is added in SqlcipherExtension to support DSL script controlling copy destination by BuildType.
- Option added to copy includes required by cinterop

### 0.3.1 2022-01-15

- Support for Android NDK builds on Mac host
- Minor changes in OpenSSL extension default handling of Configure options
- Readme changes

### 0.3.0 2022-01-11

- Support MacOS, IOS and IOS Simulator 64 bit builds on Mac hosts
- Readme changes

### 0.2.5 2021-08-15
*Added*

- Kotlin 1.5.31 and Gradle 7.3.x.

### 0.2.0 2021-08-15
*Added*

- Support for Gradle 7.x by improving labeling of properties in tasks to conform to the new requirements.
- Tested/built with Gradle 7.1.1
- Support for OpenSSL 3.x
- Support for NDK versions r22 and r23 which have slightly changed directory structures
- Make separate source directories for each build type, for both OpenSSL and SqlCipher.  Both build processes use the source directory and subdirectories within it as working/output diurectories. Keeping each build type in separate source directories retains all the intermediate output files for potential use, and avoids gradle 7.x warnings about overlapping output directories across build tasks. 

*Changed*

- Replaced ANDROID_SDK_HOME usage with ANDROID_SDK_ROOT

### 0.1.1 2020-11-12

Minor fix

### 0.1.0 2020-10-06

Original release, using Gradle 6.6.1