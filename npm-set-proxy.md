
The error `ECONNRESET` means that the network connection was unexpectedly reset. Since you use a proxy on Ubuntu, npm may not be using your proxy correctly, or the proxied connection may have been interrupted.

Previously, your Ubuntu proxy configuration used these ports:

| Proxy protocol | Address | Port |
|---|---|---|
| HTTP/HTTPS | 127.0.0.1 | 10809 |
| SOCKS5 | 127.0.0.1 | 10808 |

Assuming these ports have not changed, you can configure npm as follows.

## 1. Configure npm to use your proxy

I recommend using your HTTP proxy on port `10809` for npm.

```bash
npm config set proxy http://127.0.0.1:10809
npm config set https-proxy http://127.0.0.1:10809
```

Note that both settings use `http://`. This is correct when your local proxy provides an HTTP proxy interface, even when the destination website uses HTTPS.

Verify the configuration:

```bash
npm config get proxy
npm config get https-proxy
npm config get registry
```

Expected output:

```text
http://127.0.0.1:10809
http://127.0.0.1:10809
https://registry.npmjs.org/
```

These settings are persistent and normally stored in:

```bash
~/.npmrc
```

You do not need to configure them again every time you open a terminal.

## 2. Test whether your proxy is working

First, check whether your proxy service is listening on the expected ports:

```bash
ss -lntp | grep -E '10808|10809'
```

Test access to the npm official registry through your proxy:

```bash
curl -I -x http://127.0.0.1:10809 \
  https://registry.npmjs.org/
```

If successful, you should receive an HTTP `200` response.

Then test npm itself:

```bash
npm ping
```

Expected output:

```text
npm notice PING https://registry.npmjs.org/
npm notice PONG 850ms
```

Also test whether npm can retrieve OpenClaw package information:

```bash
npm view openclaw version
```

If these commands succeed, your npm connection is working.

## 3. Configure proxy environment variables

In addition to npm's own configuration, I recommend setting proxy environment variables for the current terminal session. This can help other programs invoked during installation.

```bash
export http_proxy="http://127.0.0.1:10809"
export https_proxy="http://127.0.0.1:10809"

export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"

export no_proxy="localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"
```

Verify:

```bash
env | grep -i proxy
```

npm officially supports these HTTP and HTTPS proxy environment variables. [docs.npmjs.com](https://docs.npmjs.com/using-npm/config/?utm_source=chatgpt.com)

The difference between these two configuration methods is:

| Configuration method | Scope | Persistent |
|---|---|---|
| `npm config set proxy` | npm | Yes |
| `npm config set https-proxy` | npm | Yes |
| `export http_proxy` | Supporting command-line programs | No |
| `export https_proxy` | Supporting command-line programs | No |
| Configuration in `~/.bashrc` | Future interactive Bash sessions | Yes |

## 4. Increase npm network timeout and retries

If your proxy connection is unstable or slow, you can increase npm's network tolerance.

```bash
npm config set fetch-retries 5
npm config set fetch-retry-mintimeout 10000
npm config set fetch-retry-maxtimeout 120000
npm config set fetch-timeout 600000
```

| Parameter | Configured value |
|---|---|
| `fetch-retries` | 5 retries |
| `fetch-retry-mintimeout` | 10 seconds |
| `fetch-retry-maxtimeout` | 120 seconds |
| `fetch-timeout` | 10 minutes |

This helps with temporary connection interruptions, although it will not fix an incorrectly configured proxy.

## 5. Retry installing OpenClaw

Since your Node.js and npm are already installed successfully through NVM, you can directly install OpenClaw using npm without running the entire automatic installer again.

```bash
npm install -g openclaw@latest --allow-scripts=openclaw
```

The `--allow-scripts=openclaw` option is included in the current official OpenClaw installation instructions and is particularly relevant to your npm 11.20.0 version. [GitHub](https://github.com/openclaw/docs/blob/main/docs/install/installer.md?utm_source=chatgpt.com)

After successful installation:

```bash
openclaw --version
```

Then start the configuration wizard:

```bash
openclaw onboard --install-daemon
```

**Do not use `sudo npm install`**, because your Node.js environment is managed by NVM under your home directory.

## 6. If installation still fails

### Check exactly which download failed

Run npm with verbose logging:

```bash
npm install -g openclaw@latest \
  --allow-scripts=openclaw \
  --loglevel verbose
```

You can also investigate your existing npm debug log:

```bash
grep -Ei 'ECONNRESET|https?://|error' \
  ~/.npm/_logs/2026-12-12T01_43_09_594Z-debug-0.log \
  | tail -n 60
```

This will help identify whether the failure occurred when accessing the npm registry, downloading a dependency or accessing another service such as GitHub.

### Configure Git to use your proxy if GitHub access fails

```bash
git config --global http.proxy http://127.0.0.1:10809
```

Test GitHub connectivity:

```bash
git ls-remote https://github.com/openclaw/openclaw.git HEAD
```

### Alternative: Use a Chinese npm registry mirror

If the official npm registry remains unstable, you can try the npmmirror registry:

```bash
npm config set registry https://registry.npmmirror.com
```

Test it:

```bash
npm ping
npm view openclaw version
```

However, I recommend trying the official npm registry through your proxy first. A mirror may have synchronization delays, and using a mirror introduces another party into the software supply chain.

Restore the official registry with:

```bash
npm config set registry https://registry.npmjs.org/
```

## 7. How to remove npm proxy settings

If you stop using your proxy in the future:

```bash
npm config delete proxy
npm config delete https-proxy
```

Remove the proxy environment variables from the current terminal:

```bash
unset http_proxy https_proxy
unset HTTP_PROXY HTTPS_PROXY
```

## 8. Recommended commands for your current situation

For convenience, here is the complete sequence I recommend you execute first:

```bash
# Configure npm proxy
npm config set proxy http://127.0.0.1:10809
npm config set https-proxy http://127.0.0.1:10809

# Configure official npm registry
npm config set registry https://registry.npmjs.org/

# Configure proxy environment variables
export http_proxy="http://127.0.0.1:10809"
export https_proxy="$http_proxy"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
export no_proxy="localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"

# Improve network reliability
npm config set fetch-retries 5
npm config set fetch-retry-mintimeout 10000
npm config set fetch-retry-maxtimeout 120000
npm config set fetch-timeout 600000

# Test connectivity
npm ping
npm view openclaw version
```

If both tests succeed, execute:

```bash
npm install -g openclaw@latest --allow-scripts=openclaw
```

Then:

```bash
openclaw --version
openclaw onboard --install-daemon
```

There is no indication that you need to reinstall or downgrade Node.js.

I would first focus on getting `npm ping` and `npm view openclaw version` to work. If either fails, send me its output, and we can investigate the specific network problem rather than repeatedly running the entire OpenClaw installer.

Also, keep npm's SSL certificate verification enabled. Disabling `strict-ssl` is neither necessary nor an appropriate fix for `ECONNRESET`.
