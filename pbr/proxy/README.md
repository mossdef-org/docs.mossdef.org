# Using a proxy with pbr (sing-box, hev-socks5-tunnel)

*For pbr 1.2.4 and 1.2.5. Tested with pbr 1.2.4-r4 on OpenWrt 25.12, hev-socks5-tunnel 2.21.0 and sing-box 1.13.21.*

`pbr` can send selected devices or destinations through a proxy (SOCKS5, Shadowsocks, VLESS, ...). `pbr` does not speak any proxy protocol itself. A separate program does, and it creates a **TUN device**: a network device where every packet routed into it goes to the proxy. For `pbr` that is an interface like any VPN tunnel, so the normal policies work.

Two programs from the OpenWrt package feed can do this:

| Program | Proxy protocols | Size |
|---|---|---|
| `hev-socks5-tunnel` | SOCKS5 | small |
| `sing-box` | many, see its [documentation](https://sing-box.sagernet.org/configuration/outbound/) | about 50 MB, so not for routers with little flash |

There are three things to set up: the program, an interface in OpenWrt, and a policy.

## 1. The program

Three rules for its configuration:

- **Let the device name start with `tun`**, for example `tun-proxy`. `pbr` recognises the interface by that name, also while the program is stopped. With another name the traffic can leave through your normal connection after the program stops, see [When the proxy stops](#when-the-proxy-stops).
- **Do not let the program change the routing.** That is the job of `pbr`.
- **Give the program's own connections the mark of WAN** (`0x10000`, or 65536 in decimal). Then its connection to the proxy server always leaves through WAN, even if your default route is a VPN. It also prevents a loop: `pbr` leaves connections which already have one of its marks alone, so a policy which matches the router's own traffic (chain `output`) cannot send the proxy's connection back into the proxy. A mark of your own choice, outside [fw_mask](https://docs.mossdef.org/pbr/1.2.4/#fw_mask), does not protect against this.

### hev-socks5-tunnel

`/etc/hev-socks5-tunnel/main.yml`:

```yaml
tunnel:
  name: tun-proxy
  mtu: 1500
  ipv4: 172.19.0.1
  ipv6: 'fd19::1'

socks5:
  address: 203.0.113.10
  port: 1080
  udp: 'udp'
  mark: 0x10000
```

```sh
uci set hev-socks5-tunnel.@instance[0].enabled='1'
uci commit hev-socks5-tunnel
service hev-socks5-tunnel restart
```

`udp: 'udp'` needs a proxy server which supports UDP. Many SOCKS5 servers do not.

### sing-box

`/etc/sing-box/config.json`, here with a SOCKS5 server as the example:

```json
{
  "inbounds": [
    {
      "type": "tun",
      "interface_name": "tun-proxy",
      "address": [ "172.19.0.1/30", "fd19::1/126" ],
      "mtu": 1500,
      "auto_route": false,
      "strict_route": false,
      "stack": "gvisor"
    }
  ],
  "outbounds": [
    {
      "type": "socks",
      "tag": "proxy",
      "server": "203.0.113.10",
      "server_port": 1080,
      "routing_mark": 65536
    }
  ],
  "route": {
    "auto_detect_interface": false,
    "final": "proxy"
  }
}
```

`auto_route`, `strict_route`, `auto_redirect` and `auto_detect_interface` have to stay off, they work against `pbr`. The package runs `sing-box` as its own user, but creating the TUN device needs `root`:

```sh
uci set sing-box.main.enabled='1'
uci set sing-box.main.user='root'
uci commit sing-box
service sing-box restart
```

## 2. The interface and the firewall

`/etc/config/network`:

```text
config interface 'proxy'
	option proto 'none'
	option device 'tun-proxy'
```

`/etc/config/firewall`:

```text
config zone
	option name 'proxy'
	option input 'REJECT'
	option output 'ACCEPT'
	option forward 'REJECT'
	option masq '1'
	option masq6 '1'
	option mtu_fix '1'
	list network 'proxy'

config forwarding
	option src 'lan'
	option dest 'proxy'
```

```sh
service network reload
service firewall restart
```

## 3. The policy

```text
config policy
	option name 'TV through the proxy'
	option interface 'proxy'
	option src_addr 'AA:BB:CC:DD:EE:FF'
```

```sh
uci set pbr.config.enabled='1'
uci commit pbr
service pbr restart
```

Use the **MAC address** of the device if you have IPv6. With an IPv4 address in `src_addr` only its IPv4 traffic goes to the proxy, and its IPv6 traffic leaves through the normal connection.

Local networks do not go through the proxy: your LAN and other networks the router knows stay directly reachable.

### DNS

The router resolves names itself, over its own connection, so the DNS requests do not go through the proxy.

#### For a domain

To send a domain through the proxy together with its DNS requests, use a public DNS server which the router does **not** use yet, only for that domain. Then route the address of that server through the proxy. This example uses OpenDNS (`208.67.222.222`).

`/etc/config/dhcp`, one extra line in the `dnsmasq` section:

```text
	list server '/example.com/208.67.222.222'
```

`/etc/config/pbr`. The chain of the second policy is `output`, because these requests come from the router itself:

```text
config policy
	option name 'example.com through the proxy'
	option interface 'proxy'
	option dest_addr 'example.com'

config policy
	option name 'DNS server through the proxy'
	option interface 'proxy'
	option dest_addr '208.67.222.222'
	option chain 'output'
```

```sh
service dnsmasq restart
service pbr restart
```

This includes the subdomains. All other names keep using the normal DNS servers and the normal route. If the router already uses this DNS server, for example because it is set on the WAN interface, those requests go through the proxy too, so choose another one. The proxy has to support UDP.

#### For a device

If all traffic of a device goes through the proxy, as in the example above, a [DNS policy](https://docs.mossdef.org/pbr/1.2.4/#dns-policies) is enough to send its DNS requests there too:

```text
config dns_policy
	option name 'TV DNS'
	option src_addr 'AA:BB:CC:DD:EE:FF'
	option dest_dns '208.67.222.222 2620:119:35::35'
```

A DNS policy only redirects the requests, it does not choose the route. If only a part of the traffic of the device goes through the proxy, also add a policy for its `dest_port` 53.

Without the IPv6 address the router still answers the requests it gets over IPv6. The device no longer asks the router for names, so for this device policies with a domain name no longer work reliably, and names of local devices and ad blocking on the router do not work.

## Check that it works

On the router, the table of the interface must have a default route to the device:

```sh
ip route show table pbr_proxy
```

```text
default dev tun-proxy scope link
```

On the device itself, a site which shows your address must show the address of the proxy server.

## When the proxy stops

With [Strict Enforcement](https://docs.mossdef.org/pbr/1.2.4/#strict-enforcement) on, which is the default, the traffic of the policy is blocked while the proxy is not running, and it works again when the proxy is back. The same applies when `pbr` starts before the proxy does.

There is a short gap: if the program stops while `pbr` is running, traffic can leave through your normal connection until `pbr` has handled the event. Keep [procd_reload_delay](https://docs.mossdef.org/pbr/1.2.4/#procd_reload_delay) at 0 to keep it short. Do not rely on this setup where nothing may ever leak.

If the device name does not start with `tun`, this protection does not work: `pbr` no longer recognises the interface once the device is gone, and the traffic keeps leaving through your normal connection.

## Known limits

- The mark `0x10000` is the default of [uplink_mark](https://docs.mossdef.org/pbr/1.2.4/#uplink_mark). If you changed that option, use your value.
- To let the proxy connect through a VPN instead of WAN, use the mark of that interface. `ip rule` shows it: look for the line with `lookup pbr_<interface>`. These marks depend on the order of the interfaces in `/etc/config/network`, so check again after you add or remove one.
- An interface named `xray_<port>` in a policy is not an alternative. Use a TUN device as described here.
