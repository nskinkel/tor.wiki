## Refactoring
The goal here is to refactor the path selection code to have a more clear interface with the rest of tor, be more isolated from the rest of tor, and to collect all the path selection-related stuff into one place.

### Files that deal with path selection (possibly not exhaustive list)
* [circuitbuild.c](../tree/master/src/or/circuitbuild.c)
* [entrynodes.c](../tree/master/src/or/entrynodes.c)
* [routerlist.c](../tree/master/src/or/routerlist.c)



### Proposed changes
A note on some design decisions: I'm trying to make path selection as isolated as possible (within reason). With that in mind, the idea is that pathsel will only know about nodes, not cpaths. pathsel will take some args (tbd) and produce a smartlist of nodes. The caller can do what they want with this list; for circuits, that probably will mean calling a new function like cpath_from_smartlist or something.

#### ```pathsel.h```
* const smartlist_t *choose_onion_path(XXX)
* const node_t *choose_entry_guard(XXX)
* const node_t *choose_tor2web_rendezvous_node(XXX)

#### ```pathsel.c```
* 