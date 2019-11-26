https://golang.org/src/net/cgo_unix.go
```
	result := make(chan portLookupResult, 1)
	go cgoPortLookup(result, &hints, network, service)
	select {
	case r := <-result:
		return r.port, r.err, true
	case <-ctx.Done():
		// Since there isn't a portable way to cancel the lookup,
		// we just let it finish and write to the buffered channel.
		return 0, mapErr(ctx.Err()), false
	}
```

```
func cgoLookupCNAME(ctx context.Context, name string) (cname string, err error, completed bool) {
	if ctx.Done() == nil {
		_, cname, err = cgoLookupIPCNAME("ip", name)
		return cname, err, true
	}
	result := make(chan ipLookupResult, 1)
	go cgoIPLookup(result, "ip", name)
	select {
	case r := <-result:
		return r.cname, r.err, true
	case <-ctx.Done():
		return "", mapErr(ctx.Err()), false
	}
}
```


https://golang.org/src/net/dial.go

```
func (sd *sysDialer) dialSerial(ctx context.Context, ras addrList) (Conn, error) {
	var firstErr error // The error from the first address is most relevant.

	for i, ra := range ras {
		select {
		case <-ctx.Done():
			return nil, &OpError{Op: "dial", Net: sd.network, Source: sd.LocalAddr, Addr: ra, Err: mapErr(ctx.Err())}
		default:
		}
```


https://github.com/golang/go/issues/19856

@quentinmit, no they are not trying to wait, they are only doing a polling check. What they "should" be doing is:
```
var err error
select {
case <-ctx.Done():
    err = ctx.Err()
default:
   // ok
}
if err != nil
```
instead of if ctx.Err() != nil. But that's going to be a hard sell.


@alercah You're correct that Err can use exactly the same synchronization as Done under the hood, and in that respect it's not really any worse. The fact that they're so similar is the problem, though: I would bet that to the median programmer ctx.Err() looks like it should be a lot cheaper than select.



As for how to do that, I guess we could go to some trouble that finds places where code says:

```
err := ctx.Err()
```

and helpfully remind people that they should instead be writing:

```
var err error
select {
case <-ctx.Done():
    err = ctx.Err()
default:
   // ok
}
```

That doesn't seem like an improvement though. Better to redefine ctx.Err() to match existing usage, implementations, and expectations.

