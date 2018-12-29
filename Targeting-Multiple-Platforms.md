If you are targeting multiple platforms you can wrap calls to these functions in #defines

``` C#
#if NETFX_CORE
	// Windows store implementation here
#else
	// Another implementation here (e.g. Android / IOS)
#endif
```