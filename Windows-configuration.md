# without java installation

Download open jdk 8 it from here:

- https://github.com/AdoptOpenJDK/openjdk8-upstream-binaries/releases/download/jdk8u292-b10/OpenJDK8U-jdk_x64_linux_8u292b10.tar.gz

Decompress it on any folder and export these values on the CMD shell:

```
set JAVA_HOME=C://foo/bar/jdk8u292-b10
set PATH=%PATH%;%JAVA_HOME%/bin
```

# With java installer

Search on google and download the installer, next, next. 

> Note: Search the open jdk 8 windows installer is not easy. 


# Validation

Regardless of the method you chose, the following command should returns you a valid 8 version

```
java -version


openjdk version "1.8.0_xyz"
OpenJDK Runtime Environment (build 1.8.xyz)
OpenJDK 64-Bit Server VM
```

## 