# To build OAuth2 Proxy

## Ubuntu
```bash
apt-get install golang
export GOPATH=~/.go
git clone https://github.com/bitly/oauth2_proxy.git
go get -d -v .
go build

# Bundle for a Release
mkdir oauth2_proxy-2.1.1.linux-amd64.go1.6.2
tar czvf oauth2_proxy-2.1.1.linux-amd64.go1.6.2.tar.gz oauth2_proxy-2.1.1.linux-amd64.go1.6.2/
```
