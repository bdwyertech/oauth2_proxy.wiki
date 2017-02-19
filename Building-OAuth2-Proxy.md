# To build OAuth2 Proxy

## Mac
```bash
# Fix GIT to allow redirects
git config --global http.https://gopkg.in.followRedirects true
```

## Ubuntu
```bash
apt-get install golang
export GOPATH=~/.go
git clone https://github.com/bitly/oauth2_proxy.git
go get -d -v .
go build

# Bundle for a Release
reldir="oauth2_proxy-2.1.1.linux-amd64.go1.6.2"
mkdir $reldir
mv oauth2_proxy $reldir
tar czvf ${reldir}.tar.gz ${reldir}/
```

## Custom Branches
```bash
cd $GOPATH/src/github.com/bitly/
rm -rf oauth2_proxy
ln -s ~/GIT/oauth2_proxy/ oauth2_proxy
```