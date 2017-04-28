Here I present you an example of the syntax.
```
# These definitions are Lists of ports.
portset {
    # The Port Table 'open_ports'
    open_ports [ ssh, smtp, smtps, imaps, http, https ]
}

# These definitions are Lists of IP-addresses or networks.
ipset {
    # http://en.wikipedia.org/wiki/Reserved_IP_addresses
    blocked_nets [
        '0.0.0.0/8'
        '10.0.0.0/8'
        '127.0.0.1/8'
        '169.254.0.0/16'
        '172.16.0.0/12'
        '192.0.2.0/24'
        '192.88.99.0/24'
        '192.168.0.0/16'
        '198.18.0.0/15'
        '198.51.100.0/24'
        '203.0.113.0/24'
        '224.0.0.0/4'
        '240.0.0.0/4'
    ]
}

# And finally, the filter rules.
filter {
    # Input-Ruleset, called 'e1k0_in'
    # Keep in mind: Last matching rule wins.
    #    (Like OpenBSD's PF, Unlike Linux' iptables)
    e1k0_in [
        # Block all traffic!
        { action block }

        # Allow all ports from 'open_ports'
        { port { to open_ports }, type tcp, action pass }

        # Block Reserved IP addresses!
        { ip { from blocked_nets }, action block }
        { ip { to blocked_nets }, action block }
    ]
}
```