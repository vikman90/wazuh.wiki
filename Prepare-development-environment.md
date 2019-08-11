This page shows the steps we need to follow in order to prepare a development environment to build Wazuh.

See [[External dependencies]] for a more detailed description of each dependency.

## Debian 10+ / Ubuntu 18.10+

    apt-get update
    apt-get install -y gcc make libssl-dev libyaml-dev libcjson-dev

## Older Debian / Ubuntu

    apt-get update
    apt-get install -y g++ make curl libssl-dev libyaml-dev libcjson-dev
    curl -OL https://github.com/DaveGamble/cJSON/archive/v1.7.12.tar.gz
    tar -zxf v1.7.12.tar.gz
    cd cJSON-1.7.12
    make && make install

## CentOS

    yum install -y gcc make curl openssl-devel libyaml-devel
    curl -OL https://github.com/DaveGamble/cJSON/archive/v1.7.12.tar.gz
    tar -zxf v1.7.12.tar.gz
    cd cJSON-1.7.12
    make && make install

## macOS

    CI= /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    brew install libyaml cjson

## FreeBSD

    pkg install -y gcc gmake libyaml libcjson