# JWT

A JWT plugin for gin, iris, go-frame, beego, go-zero, go-chassis, go-kit and other frameworks

## Use


Demo

```go
package main

import (
	"fmt"
	"log"
	"github.com/xbaseio/xbase/utils/xjwt"
)

func main() {
	auth, err := xjwt.NewJWT(
		xjwt.WithIssuer("backend"),
		xjwt.WithSignAlgorithm(xjwt.HS256),
		xjwt.WithSecretKey("secret"),
		xjwt.WithValidDuration(3600),
		xjwt.WithLookupLocations("header:Authorization"),
		xjwt.WithIdentityKey("uid"),
	)
	if err != nil {
		log.Fatal("create xjwt instance failed:" + err.Error())
    }

	token, err := auth.GenerateToken(xjwt.Payload{
		"uid":     1,
		"account": "xbase",
	})
	if err != nil {
		log.Fatal("Generate token failed:" + err.Error())
	}

	fmt.Println(token)
}
```
