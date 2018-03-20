Setting up DNS against github pages:

For Gandi.net, you need to add two ['A' records](https://wiki.gandi.net/dokuwiki/en/dns/zone/a-record) after [setting a custom domain on the Github repo](https://help.github.com/articles/adding-or-removing-a-custom-domain-for-your-github-pages-site/). Other domain registrars support the ALIAS/ANAME approach (untested).

The Github IPs for 'A' records are [listed here](https://help.github.com/articles/setting-up-an-apex-domain/#configuring-an-alias-or-aname-record-with-your-dns-provider).

Don't forget to add *both* records:

```
type: A
name: @
IPv4: 192.30.252.153
```

```
type: A
name: @
IPv4: 192.30.252.154
```