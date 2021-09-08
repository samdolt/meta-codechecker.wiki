# CI SSTATES generation

```bash
cd
mkdir workdir && cd workdir
OE_VERSION_NAME=hardknott
OE_VERSION=3.3.2
git clone --depth 1 -b "${OE_VERSION_NAME}-${OE_VERSION}" https://git.yoctoproject.org/git/poky
cd poky
git clone --depth 1 -b ${OE_VERSION_NAME} https://github.com/openembedded/meta-openembedded.git
git clone --depth 1 -b ${OE_VERSION_NAME} https://github.com/kraj/meta-clang.git
git clone --depth 1 -b master https://github.com/dl9pf/meta-codechecker.git

docker run --rm -it -v $(pwd):$(pwd) crops/poky --workdir=$(pwd)

source $(pwd)/oe-init-build-env
bitbake-layers add-layer ../meta-openembedded/meta-oe
bitbake-layers add-layer ../meta-openembedded/meta-python
bitbake-layers add-layer ../meta-clang
bitbake-layers add-layer ../meta-codechecker
bitbake simple-helloworld

exit

tar -cvf sstate-cache.tar sstate-cache
curl --upload-file ./sstate-cache.tar https://transfer.sh/sstate-cache.tar

```