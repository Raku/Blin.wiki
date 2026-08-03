Having trouble connecting to https://raw.githubusercontent.com/ugexe/Perl6-ecosystems/master/p6c1.json ? might be related to ipv6. Adding

```
185.199.108.133 raw.githubusercontent.com
```

to `/etc/hosts` to force ipv4 seems to help.