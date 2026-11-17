# Tools

| Tool                              | IPv4 MPLS   | IPv4 interface info | IPv6 MPLS    | IPv6 interface info |
|-----------------------------------|-------------|---------------------|--------------|---------------------|
| mtr (0.96)                        | `-e` (text) | no                  | `-e` (text)  | no                  |
| traceroute (Dmitry Butskoy 2.1.6) | `-e`        | `-e`                | `-e`, broken | `-e`, broken        |
| traceroute (GNU inetutils 2.8)    | no          | no                  | —IPv4 only—  | —IPv4 only—         |
| dublin-traceroute (0.4.2)         | yes         | raw/undecoded       | —IPv4 only—  | —IPv4 only—         |


Note the mtr Gtk GUI doesn't display ICMP extensions even if `-e` is given.  Add `-t` to force text mode.