# Ryu application APIs

## RyuApp class and class members

A Ryu application is a python module which defines a subclass of
app_manager.RyuApp.
If two or more such classes are defined in a module, the first one
(by name order) will be used.

A RyuApp subclass can have attributes with the following special names,
which are recognized by app_manager.
### _CONTEXTS
A dictionary to list contexts used by this Ryu Application.
Its key is a name of context and its value is an ordinary class
which implements the context.  The class is instantiated by app_manager
and the instance is shared among RyuApp subclasses which has _CONTEXTS
member with the same key.  A RyuApp subclass can obtain a reference to
the instance via its __init__'s kwargs as the following.
```python
    _CONTEXTS = {
        'network': network.Network,
        'dpset': dpset.DPSet,
    }

    def __init__(self, *args, *kwargs):
        self.network = kwargs['network']
```

### OFP_VERSIONS
A list of supported OpenFlow versions.
```python
    OFP_VERSIONS = [ofproto_v1_0.OFP_VERSION,
                    ofproto_v1_2.OFP_VERSION]
```
