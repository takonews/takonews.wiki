## Development

```
go get -u github.com/takonews/takonews-batch
mysql -u root -p
> create database if not exists takonews_development;
godep restore
go run main.go
```

## Deployment

```
go get -u github.com/takonews/takonews-batch
mysql -u root -p
> create database if not exists takonews_production;
godep restore
go run main.go
```

## Local testing

```
go test -v $(go list ./... | grep -v vendor)
```
