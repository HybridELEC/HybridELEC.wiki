If you don't trust the images available on [release page](https://github.com/7Ji/HybridELEC/releases) or you just want some challenge, this is how you can build the -ng version of HybridELEC by yourself:
````
# clone the repo
git clone https://github.com/7Ji/HybridELEC
cd HybridELEC

# set some shared environment variables
export PROJECT=Amlogic-ce
export DEVICE=Amlogic-ng

# optionally set builder name
export BUILDER_NAME=7Ji

# checkout the CoreELEC branch
git checkout coreelec-19

# set version for CoreELEC
export HYBRID_VERSION_CE=19.4-Matrix
export CUSTOM_VERSION=${HYBRID_VERSION_CE}-hybrid

# build CE kernel and system images
make system

# checkout the EmuELEC branch
git checkout emuelec-4.5

# set version for EmuELEC
export HYBRID_VERSION_EE=v4.5
export CUSTOM_VERSION=${HYBRID_VERSION_EE}-hybrid

# build EE kernel and system images
make system

# get back to the main branch
git checkout hybrid-ng

# combine the image
make
````