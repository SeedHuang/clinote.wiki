获得全局node_modules的路径
```
$ npm config ls
; cli configs
metrics-registry = "http://registry.npm.bilibili.co/"
scope = ""
user-agent = "npm/6.8.0 node/v8.9.4 darwin x64"

; userconfig /Users/SeedHuang/.npmrc
registry = "http://registry.npm.bilibili.co/"

; node bin location = /usr/local/bin/node
; cwd = /usr/local/lib/node_modules
; HOME = /Users/SeedHuang
; "npm config ls -l" to show all defaults.
```

你会发现cwd对应的路径