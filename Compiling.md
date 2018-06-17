# Building from the source

You will need the latest version of the Go programming language.

If you already have the go1.10.1 installed, skip to [download-aquachain-monorepo](#download-aquachain-monorepo)

If there is a newer version of go, use that.

### Installing Go on Linux

```
wget https://dl.google.com/go/go1.10.1.linux-amd64.tar.gz
sudo tar xvaf go1.10.1.linux-amd64.tar.gz -C /usr/local/
```
Add go to path (consider adding this to $HOME/.bashrc)

```
export PATH=$PATH:/usr/local/go/bin
```

Check go is installed

```
which go
go version
```

### Installing Go on Mac OS X

```
wget https://dl.google.com/go/go1.10.1.darwin-amd64.pkg
sudo tar xvaf go1.10.1.darwin-amd64.pkg -C /usr/local/
```
Add go to path (consider adding this to $HOME/.bashrc)

```
export PATH=$PATH:/usr/local/go/bin
```

Check go is installed

```
which go
go version
```



## Installing Aquachain RPC node on openbsd

Install git, go, build aquachain and start RPC server on 127.0.0.1:8543

```
su
pkg_add git
pkg_add go
exit
go get -d -v gitlab.com/aquachain/aquachain
cd go/src/gitlab.com/aquachain/aquachain/
make
./build/bin/aquachain -rpc
```

## Download Aquachain Monorepo

```
go get -v -d github.com/aquanetwork/aquachain
cd $(go env GOPATH)/src/github.com/aquanetwork/aquachain
```

If you are contributing, you will want to 'fork' the main repo on github, and add your fork like so, changing `your-name` and `patch-1` to whatever you need:

```
git remote add fork git@github.com:yourname/aquachain.git
git checkout -b patch-1
```

When done making commits, use `git push fork patch-1` and open a pull request.

## Compiling

In the base directory of the repository, you can run a variety of 'make' targets.

When finished compiling, they are in the `./build/bin` directory.

Aquachain command

```
make
```

Aquaminer command

```
make aquaminer
```

Available make targets on linux

```
all                       aquachain-linux-arm-5     aquaminer
android                   aquachain-linux-arm-6     archive
aquachain                 aquachain-linux-arm64     clean
aquachain-cross           aquachain-linux-arm-7     devtools
aquachain-darwin          aquachain-linux-mips      evm
aquachain-darwin-386      aquachain-linux-mips64    install
aquachain-darwin-amd64    aquachain-linux-mips64le  ios
aquachain-linux           aquachain-linux-mipsle    race
aquachain-linux-386       aquachain-windows         release
aquachain-linux-amd64     aquachain-windows-386     swarm
aquachain-linux-arm       aquachain-windows-amd64   test

```

## Cross Compilation

This is how releases are made, with Docker and xgo. Here we build only amd64 targets, Windows, Linux, OSX (darwin).

`xgo -out aquachain-1.5.2 --remote https://github.com/aquanetwork/aquachain  --branch master --pkg cmd/aquachain --targets='*/amd64' github.com/aquanetwork/aquachain`

Then zip:

```
for i in aquachain-1.5.2-*; do zip $i.zip $i; done
```

Then hash:

```
sha256sum * | grep -v zip
```

