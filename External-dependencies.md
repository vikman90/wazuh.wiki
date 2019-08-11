# Build tools

We will need the GNU C Compiler (_gcc_) and the GNU Make tool (_make_).

## Install

### Debian

    apt-get install -y gcc make

### CentOS

    yum install -y gcc make

### macOS

    CI= /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

### FreeBSD

    pkg install -y gcc gmake

# cJSON

This library helps parsing and building JSON strings.

It's used by:

|Components  |Notes                                                            |
|------------|-----------------------------------------------------------------|
|Logcollector|Log enrichment with labels, and Eventchannel as of version 3.8.0.|
|Analysisd   |Alert and archive output in JSON format.                         |
|Logging     |Daemons can log in JSON format.                                  |
|Syscollector|Output is JSON.                                                  |
|SCA         |Output is JSON.                                                  |
|FIM         |Output is in JSON as of version 3.11.                            |

### Reference

https://github.com/DaveGamble/cJSON

## Install

### Debian 10+ and Ubuntu 18.10+

    apt-get install -y libcjson-dev

### Older Debian / Ubuntu

    apt-get install -y curl
    curl -OL https://github.com/DaveGamble/cJSON/archive/v1.7.12.tar.gz
    tar -zxf v1.7.12.tar.gz
    cd cJSON-1.7.12
    make && make install

### Centos

    yum install -y curl
    curl -OL https://github.com/DaveGamble/cJSON/archive/v1.7.12.tar.gz
    tar -zxf v1.7.12.tar.gz
    cd cJSON-1.7.12
    make && make install

### macOS

    brew install cjson

### FreeBSD

    pkg install -y libcjson

# OpenSSL

OpenSSL is an support library for SSL that includes encryption tools.

|Components          |Notes                                                 |
|--------------------|------------------------------------------------------|
|Agentd & Remoted    |Communication protocol encryption: Blowfish and AES.  |
|Auth                |Communication protocol encryption: SSL v3 to TLS v1.2.|
|FIM                 |Calculation of files' MD5 and SHA sums.               |
|Agent key generation|It includes MD5 of random strings.                    |
|Agent upgrade       |Verification of WPK file's X509 certificate.          |
|Command execution   |Commands may request binary's SHA sum verification.   |

### Reference

https://www.openssl.org

## Install

### Debian and Ubuntu

    apt-get install -y libssl-dev

### CentOS

    yum install -y openssl-devel

# LibYAML

This is a support library to parse YAML strings.

|Components|Notes                                                         |
|----------|--------------------------------------------------------------|
|Remoted   |Load remote shared configuration settings file (_files.yaml_).|
|SCA       |Parse policies files.                                         |

### Reference

https://github.com/yaml/libyaml

## Install

### Debian and Ubuntu

    apt-get install -y libyaml-dev

### CentOS

    yum install -y libyaml-devel

### FreeBSD

    pkg install -y libyaml