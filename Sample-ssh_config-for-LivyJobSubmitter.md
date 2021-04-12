# config looks like below
<pre>
Host router
    HostName 76.121.243.131
    User admin
    IdentityFile home

Host gw
    User root
    ProxyCommand ssh router -W 10.0.0.18:60000
    IdentityFile home

Host spnode1
    User root
    ProxyCommand ssh gw -W spnode1:22
    IdentityFile home
</pre>

# ssh_config.keys looks like below:
<pre>
{
    "home": "-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEA..."
}
</pre>