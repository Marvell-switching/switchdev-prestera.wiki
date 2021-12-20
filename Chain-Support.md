## Chain Support

By default, when tc filter (rule) is added and `chain` parameter is ommitted, the `tc` assumes chain 0 as a default chain used by the user. Chain 0 is also a chain which is processed by the ACL first. There is no implicit jump from chain 0 to other chains, the other chain except default 0 are not processed by default. If user wants to process rules in another chain, the `goto` action of filter should be used for rule in chain 0.

To insert a filter into a specific chain, the `chain` parameter of `tc filter` command should be used:

```
tc filter add dev <DEV> ingress chain <CHAIN-INDEX> flower [MATCH(s)] action <ACTION>
```

Where, `CHAIN-INDEX` is 0, 1, or 2.

Chain, if not created by user, is created implicitly when filter is added. Similarly, after the last filter is removed from the chain, implicitly created chain is destroyed. It is also possible to explicitly create and destroy chains:

```
tc chain add dev <DEV> ingress chain <CHAIN-INDEX>
tc chain del dev <DEV> ingress chain <CHAIN-INDEX>
```

To show the list of `tc` chains, the folowing command can be used:

```
tc chain show dev <DEV> ingress
```

Example. Create/show/destroy:

```
tc chain add dev sw1p1 ingress chain 1
tc chain show dev sw1p1 ingress
tc chain del dev sw1p1 ingress chain 1
```

### <a id="chain-support-limitations"></a> Assumtions and limitations

* Only `flower` filter supports chaining.
* Up to 3 chains are supported (chain index: 0, 1, 2).
* Only forward `goto` chaining is supported. Trying to set backward `goto` chain will raise an error.
* With `goto` action into unsupported chain makes the rule to be processed w/o modification and no action will be applied to packet matching that rule (e.g., the packet will be processed by next pipeline engines). No error will be thrown by the tc tool.
* Multiple actions with `goto` are not supproted.

## Chain Template Support

Whenever a chain is created (implicit chain 0 or any other), the driver allocates enough memory for using all possible supported match keys in the filter that will be on that chain. In case of not using all matches in the filter, some of the memory will be wasted (not used) and number of rules will not be affected e.g., the total number of possible rules will be the same.
To overcome this problem and use TCAM memory more efficiently, the tc chain template feature can be used. The users often know in advance, what keys they will want to use on a given chain. For example, they may only need matching on a destination IP address.

Chain templates allow user to specify the shape that filters on this chain are going to have. Driver then can use the provided information to configure the HW optimally to support the requested matching keys.
To configure templates in the chain, the user has to explicitly create a chain with a template. The configuration looks like this:

```
tc chain add dev <DEV> ingress chain <CHAIN-INDEX> flower <MATCH-TEMPLATE>
```

Where, MATCH-TEMPLATE is the match list used by the user in this chain. The format is same as specifying matches when adding the filters. Action is not required during this operation.

For example, to create chain with source ip match with mask 16 as allowed match key in this chain:

```
tc chain add dev <DEV> ingress proto ip chain 1 flower src_ip 1.1.0.0/16
```

In this example, only flower filter with source ip match will be allowed and filters that do not match the template will be rejected by the kernel. To show and delete the chain, same commands described in [previous section](#chain-support) can be used.

More examples:

```
tc chain add dev sw1p1 ingress chain 0 proto ip flower src_ip 1.1.1.1/32 dst_ip 2.0.0.0/8

tc chain add dev sw1p1 ingress chain 1 proto ip flower ip_proto udp src_port 150-200

tc chain add dev sw1p1 ingress chain 2 src_mac 00:11:22:33:44:55
```

### Assumtions and limitations

Assumption and limitations from [previous section](#chain-support-limitations) are applied to templates.

* If chain template create fails by Switchdev driver, the command itself will not fail (kernel limitation). But, adding the HW rule into that chain will be rejected by the kernel and error will be returned.
* Maximum number of different chain templates is 6 per chain. But there is also one template reserved for NAT (this template is 20B key format) which is created in chain 1. So, the user can create 6 templates in chain 0, 5 templates in chain 1, and 6 templates in chain 2 (17 different templates in total).
* Different chain templates - are templates that have different match criteria and those criteria do not fit into any existing templates. See [next](#chain-template-reuse) section to understand how templates are allocated.

## Chain Template Reuse

As described in the chain limitation, it is possible to create 17 unique chain templates. It doesn’t mean that only 17 chains is allowed on the system. When user creates a chain template, Switchdev driver will try to reuse existing one or allocate new one based on the following algorithm:

![Chain Template Reuse Algorithm](images/acl_chain_template_reuse.png)

**Note:** in case of an error the error message is not returned to the user.
