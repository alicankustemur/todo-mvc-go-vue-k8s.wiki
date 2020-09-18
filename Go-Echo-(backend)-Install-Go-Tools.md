on **Linux**:
```bash
curl -L0 https://dl.google.com/go/go1.13.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.13.darwin-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

go version
go version go1.13 linux/amd64
```

on **macOS**:
```bash
curl -L0 https://dl.google.com/go/go1.13.darwin-amd64.tar.gz
tar -C /usr/local -xzf go1.13.darwin-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

go version
go version go1.13 darwin/amd64
```

on **Windows**:

1. [Download the zip file](https://dl.google.com/go/go1.13.windows-amd64.zip) and extract it into the directory of your choice (we suggest `c:\Go`).

2. Add the bin subdirectory of your Go root (for example, `c:\Go\bin`) to your `PATH` environment variable.

3. Setting environment variables under Windows Under Windows, you may set environment variables through the "Environment Variables" button on the "Advanced" tab of the "System" control panel. Some versions of Windows provide this control panel through the "Advanced System Settings" option inside the "System" control panel.

```bash
go version
go version go1.13 windows/amd64
```
