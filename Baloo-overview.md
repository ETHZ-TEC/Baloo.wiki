# Overview of Baloo

Baloo is a flexible framework designed to harness the potential of the Synchronous Transmissions (ST) technology and make it more accessible. The page introduces the main concepts of the framework.

### 1. The Baloo stack

Experience has shown that the design of network stacks based on ST is difficult and error-prone (in part) due to the extreme timing sensitivity of the execution of the underlying ST primitives (i.e., protocols like Glossy). This lead to monolitic stacks, where the LINK and NET layers tend to be tightly coupled.


[[/0_Ressources/stack_baloo.png|alt=A traditional ST-based network stack]]
> The traditional ST-based network stack tends to exhibit strong dependency between the NET and the LINK layers.

The essential idea of Baloo is facilitate the design of the NET layer protocol   by breaking this coupling. To do so, Baloo separes the implementation of the NET layer protocol into two parts. A generic _middleware layer_ is added in the stack to create an interface with the LINK layer. This middleware is responsible for the organization of communication and the execution of the ST primitives at the LINK layer.

![The network stack framework of Baloo][stack_baloo]
> The Baloo stack adds a middleware layer that simplies the implementation of the protocol logic of the NET layer.

[stack_baloo]: /0_Ressources/stack_baloo.png
[stack_mono]: /0_Ressources/stack_mono.png

### 2. Round-based communication

Baloo uses Time Division Multiple Access (TDMA) rounds made of communication slots.  Nodes turn their radio off between rounds to save energy. Each slot is assigned to one node, which is allowed to initiate a communication in this slot, using a given ST primitive. Glossy is used as default primitive in all slots.

![Communication rounds in Baloo][baloo_rounds]
> The Baloo organizes communication in TDMA rounds, where arbitrary many data slots are preceeded by a control slot.

[baloo_rounds]: /0_Ressources/baloo_rounds.png
### 3. Control information

The operation of Baloo relies on a central node, referred to as the _host_. The host is always assigned the first slot in each round; this slot is called the _control slot_. The control packet sent by the host in this slot plays a key role in Baloo: It is constructed such that if a node receives a control packet from the host, this nodes knows exactly
- how to execute the current communication round, and
- when to wake up for the next round.

The construction and usage of the control packet is discussed in detail in the [Control packet](Baloo-control-packet) page.

### 4. Minimal state-machine

Baloo is very flexible: based on the information contained in the control packet, all communication rounds can be different and be updated at runtime by the host. This poses the problem of a node not correctly decoding a control packet thus having possibly outdated control information. 

Consequently, Baloo adopts the following fail-safe mechanism: _a node does not participates in a communication round unless it correctly decodes the control packet_. This guarantees that, even in case of packet losses, a node will never disturb the execution of the rest of the network. For generality and simplicity, the middleware implements only a minimal state machine: A node is either in Bootstrapping, Suspended, or Running state. State transitions result from (un)successful receptions of control packets.

![Middleware state-machine][state-machine]
> The middleware in Baloo implements a minimal state machine where a node is either in Bootstrapping, Suspended, or Running state.

[state-machine]: /0_Ressources/state-machine.png

The node behavior in each of these states is discussed in detail in the [State-machine](Baloo-state-machine) page.

### 5. Callback functions

Baloo facilitates the implementation NET layer protocols with a well-defined programming interface, which is based on callback functions. At specific time points during a communication round, the middleware layer executes a set of callback functions, which contain the implementation of the protocol logic of the NET layer.

The detail of each callbacks and their intended usage is discussed in detail in the [Callbacks functions](Baloo-callbacks) page.

### 6. The pre- and post-processes

The middleware in Baloo can be configured to poll a given processe bedore (pre-process) and after (post-process) each communication round.

More details about these processes and their intended usage is discussed in detail in the [Pre- and Post-Processes](Baloo-pre-post-processes) page.

---
Next > [Baloo - Program flow](Baloo-program-flow)
