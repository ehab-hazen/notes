# Installation
## From debian package
1. add deb source
```bash
apt install ubuntu-dbgsym-keyring
echo "Types: deb
URIs: http://ddebs.ubuntu.com/
Suites: focal focal-updates focal-proposed
Components: main restricted universe multiverse
Signed-by: /usr/share/keyrings/ubuntu-dbgsym-keyring.gpg" | tee /etc/apt/sources.list.d/ddebs.sources
apt update
```
2. install from debian packages:
```bash
apt install linux-tools-common linux-tools-$(uname -r)
```
If that does not work or does not have support for desired events, install from source:
## From source
1. download linux source code and extract
```bash
curl -o linux-6.11.tar.gz https://mirrors.edge.kernel.org/pub/linux/kernel/v6.x/linux-6.11.tar.gz
tar -xvf linux-6.11.tar.gz
```
3. install required packages
```bash
apt install -y \
	make \
	gcc \
	flex \
	bison \
	pkg-config \
	libzstd1 \
	libdwarf-dev \
	libdw-dev \
	binutils-dev \
	libcap-dev \
	libelf-dev \
	libnuma-dev \
	python3 \
	python3-dev \
	python-setuptools \
	libssl-dev \
	libunwind-dev \
	libdwarf-dev \
	zlib1g-dev \
	liblzma-dev \
	libaio-dev \
	libpfm4-dev \
	libslang2-dev \
	systemtap-sdt-dev \
	libperl-dev \
	binutils-dev \
	libbabeltrace-dev \
	libiberty-dev \
	libzstd-dev

# can't find libtraceevent package so build from source
git clone --depth 1 https://git.kernel.org/pub/scm/libs/libtrace/libtraceevent.git
cd libtraceevent
make -j8
make install

# docker image can't find debuginfod
### ❓ what to do, it does work without debuginfod though
```
4. build perf
```bash
cd linux-6.11/tools/perf
make install
cp perf /usr/bin/
```

## Usage
