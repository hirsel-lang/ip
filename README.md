# ip

`hirsel.ai/ip@1` parses IP literals, performs CIDR arithmetic, classifies
destinations and looks up routes. It depends only on `std@1` and needs no
authority. To use the GitHub source, run `hirsel add github:hirsel-lang/ip --as ip`.

## Example

```hirsel
@test
fn route_and_classify() -> Result[(), ()] {
    let dst = result.unwrap(ip.addr.parse("2001:db8::7"))
    let network = result.unwrap(ip.prefix.parse("2001:db8::/32"))
    let mut routes: ip.trie.PrefixTrie[String] = ip.trie.new()
    let _ = ip.trie.insert(mut routes, network, "documentation")
    assert(option.unwrap(ip.trie.longest_prefix_match(routes, dst)) == "documentation")

    let mut blocks = ip.trie.new_set()
    ip.trie.add_prefix(mut blocks, network)
    assert(ip.trie.contains(blocks, dst))
    assert(!ip.classify.is_global_unicast(dst))
    Ok(())
}
```

## Addresses

`addr.parse` returns an `IpAddr`, either `V4(Ipv4)` or `V6(Ipv6)`. Use
`parse_v4` or `parse_v6` to require one family. IPv4 has exactly four decimal
octets without leading zeros. IPv6 accepts a final dotted IPv4 address and
one `::` that replaces at least one group. Whitespace, zones and hostnames
are rejected. `format` uses RFC 5952 lowercase hex, compresses the first
longest run of at least two zero groups and prints mapped IPv4 in dotted
decimal. `parse_addr_port` and `format_addr_port` handle `1.2.3.4:80` and
`[2001:db8::1]:443`. Ports range from 0 to 65535.

`v4(bits)` and `v6(hi, lo)` take unsigned words in network order. `compare`
orders IPv4 before IPv6, then by numeric value. `next` and `prev` return
`None` at family boundaries. `unmap` converts only `::ffff:0:0/96` to IPv4.

## Destination policy

All predicates in `classify` unmap first. For example, `::ffff:7f00:1` is
loopback and `::ffff:169.254.169.254` is link-local. Both fail the public
destination check. The individual tests are `is_loopback`, `is_private`
(RFC 1918 and unique-local IPv6), `is_link_local_unicast`, `is_shared_cgnat`,
`is_unspecified`, `is_multicast` and `is_documentation`.

`is_global_unicast` is a conservative public-destination policy based on the
IANA [IPv4](https://www.iana.org/assignments/iana-ipv4-special-registry/) and
[IPv6](https://www.iana.org/assignments/iana-ipv6-special-registry/) registries.
It excludes local, shared, reserved, documentation, benchmarking and multicast
space. IPv4 allows the two globally reachable anycasts in `192.0.0.0/24`.
Native IPv6 is restricted to `2000::/3`, excluding documentation, 6to4 and
the IETF protocol block except its globally reachable entries. This also
excludes Teredo and standard NAT64 prefixes.

For SSRF prevention, reject failed parses, validate the actual destination of
each connection and redirect, and bind the connection to the validated
address. Apply local restrictions for proxies, internal routes and custom
translation prefixes. A numeric address alone cannot establish reachability
or identify the service behind it.

## Prefixes

`prefix.parse` requires a slash and an unsigned decimal length without leading
zeros. `new` checks the same family limits (0–32 or 0–128). A `Prefix` holds
an `Ipv4Prefix` or `Ipv6Prefix`. `address`, `length` and `format` preserve
host bits. `is_canonical` tests whether those bits are zero and `masked`
clears them. For `10.4.3.2/8`, `network` returns `10.0.0.0` and `broadcast`
returns `10.255.255.255`. For IPv6, broadcast means the inclusive last address.

`net_mask` and `host_mask` return complementary addresses. `contains` and
`overlaps` respect address families, including mapped IPv6. `supernet` returns
the canonical parent or `None` at /0. `subnets(p, bits)` returns a lazy
cursor. Call `next_subnet(mut cursor)` until it returns `None`. Equal lengths
yield one canonical prefix. Shorter or out-of-range lengths are errors.

## Routing and sets

`trie.new` creates a `PrefixTrie[V]` with separate IPv4 and IPv6 roots.
`insert` and `remove` return the previous value if present. `exact_match` and
`longest_prefix_match` borrow values. Host bits have no effect on a route key.
IPv4 starts with an eight-bit index and IPv6 with six bits. The index
grows in steps to twelve and then sixteen bits. When the initial routes
share a leading IPv4 octet or IPv6 group, the index can skip those bits.
Inserting a shorter or unrelated network restores the full address index.
IPv4 packs longer prefixes into blocks, splitting on four bits at a time
even in small tables. Each leaf holds at most 32 routes. IPv6 uses
compressed radix subtrees. Shorter prefixes occupy separate slots, consulted
from longest to shortest if the subtree has no match. Removal prunes unused
branches and recycles their slots. `len` counts stored routes.

`trie.new_set` creates an `IpSet`. `add_prefix` and `add_range` merge adjacent
and overlapping intervals. Range bounds are inclusive. Reversed or mixed-family
bounds return false without changing the set. `contains` uses binary search,
`union` merges two sets in linear time, and `prefixes` yields a sorted minimal
CIDR cover. An insertion finds its place by binary search and shifts the later
intervals. `from_prefixes` loads a large list of networks in any order in
O(n log n) time.
