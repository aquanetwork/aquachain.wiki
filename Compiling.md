# Building from the source

You will need the latest version of the Go programming language.

If you already have the go1.10.1 installed, skip to [download-aquachain-monorepo](#download-aquachain-monorepo)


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



## Download Aquachain Monorepo

```
go get -v -d github.com/aquanetwork/aquachain
cd $(go env GOPATH)/src/github.com/aquanetwork/aquachain
make
make aquaminer
```