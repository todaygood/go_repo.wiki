分析一下容器是如何启动的？

setupRootfs

```go
func (l *linuxStandardInit) Init() error 
   -> system.Setctty, 
      setupNetwork
	  setupRoute
	  setupRootfs
	  label.SetProcessLabel
	  label.SetProcessLabel
	  writeSystemProperty
```	  
	  
	  
https://github.com/opencontainers/runc
