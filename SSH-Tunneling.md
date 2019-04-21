Consider three hosts: a personal AWS server with all ports open (`aws`), a school server that only allows SSH connections (`school`), and a PC hidden in the school network (`pc`).

SSH tunneling redirects *connections* from a local port (`aws:33333`), to another endpoint (`pc:22222`), via another server (`school`). Communication to `aws:33333` can be regarded as direct communication to `pc:22222`, regardless of protocol. The SSH protocol is involved in the authentication between `aws` and `school`. Here is the link of trust.

- `pc` was already accessible from `school`
- `school` trusts `aws` (with her own access to `pc`)
- `aws` allows a local user (OR anyone with access to her own port) to access `school`.

```
ssh -L 0.0.0.0:33333:pc:22222 school:ssh_port==22
```

## Examples

Once the SSH tunnel is established, these are equivalent.

### Local Access (from `aws`)
```
ssh localhost -p 33333
```
```
ssh school -p 22222
```

### Local Access (from `aws`)
```
curl localhost:33333
```
```
curl school:22222
```

### Public Access (from outside `aws`)
```
ssh aws -p 33333
```
```
ssh school -p 22222
```