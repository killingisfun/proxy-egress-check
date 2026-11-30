# Proxy egress IP checker for Python

Check which public IP a command-line request uses through an HTTP or HTTPS proxy. This small Python script compares the observed address with the IP you expect, which is useful after configuring a VPN, proxy environment variable, or CI runner.

It uses Python's standard library and makes one request. No package installation is needed.

## Requirements

- Python 3.9 or newer
- An HTTP or HTTPS proxy, if you want to test a proxied route

## Usage

Set a proxy and run the check:

```sh
HTTPS_PROXY=http://127.0.0.1:8080 python3 verify-proxy-egress.py --expected 203.0.113.10
```

On PowerShell:

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:8080"
python .\verify-proxy-egress.py --expected 203.0.113.10
```

The script prints JSON containing the expected address, the observed address, whether they match, and a link to the FPLab report. It exits with `0` for a match, `1` for a mismatch, and `2` when the request or response is invalid.

Use a compatible endpoint or adjust the timeout when needed:

```sh
python3 verify-proxy-egress.py --expected 203.0.113.10 --endpoint https://fplab.app/ip --timeout 15
```

## Data source and privacy

The default endpoint is [FPLab's public IP API](https://fplab.app/ip). It reports the source address seen by the service and may include approximate network details. The endpoint does not create a browser scan or fingerprint report. On a geolocation cache miss, the service may send the caller IP to its configured geolocation provider. Standard proxy access logs may retain request metadata under the service's logging policy.

This check describes the route used for this request. It does not guarantee that another application or destination uses the same proxy route.

## License

MIT. See [LICENSE](LICENSE).
