
---

> This page is currently under construction. At this stage, the information included here has no guarantee of being complete nor correct.

---

## Objective 
Describe the different callbacks used in Baloo, their footprint and intended basic usage.

## Overview

Baloo facilitates the implementation of NET layer protocols with a well-defined programming interface, which is based on callback functions. At specific time points during a communication round, the middleware layer executes a set of callback functions, which contain the implementation of the protocol logic of the NET layer.

Five different callback functions are defined:  
[1. on_control_slot_post()](#1-the-on_control_slot_post-callback)  
[2. on_slot_pre()](#2-the-on_slot_pre-callback)  
[3. on_slot_post()](#3-the-on_slot_post-callback)  
[4. on_round_finished()](#4-the-on_round_finished-callback)  
[5. on_bootstrap_timeout()](#5-the-on_bootstrap_timeout-callback)  

[[/0_Ressources/gmw_callbacks.png|alt=Overview of the callbacks, when they are executed during a round, and their intended usage]]
> The protocol logic, i.e., the handling of application payloads and the definition of the desired control parameters, is implemented in callback functions. These callbacks are triggered by the middleware before and after each slot and at the end of a round. The middleware schedules the wake-up of the radio core and executes the ST primitives.

The middleware protothread is initialized using the `gmw_init()` function, which has the following prototype
```c
/**
 * @brief                       Prepare the host and source implementation
 *                              structures required to start the middleware and
 *                              call the control structure initialization
 *                              functions from the middleware
 *                              (load default parameters) and the application.
 * @param host_protocol_impl    Hold the host implementation called by GMW
 * @param src_protocol_impl     Hold the source implementation called by GMW
 * @param control               Application side copy of the control structure
 */
void
gmw_init(gmw_protocol_impl_t* host_protocol_impl,
         gmw_protocol_impl_t* src_protocol_impl,
         gmw_control_t* control);

```
`gmw_protocol_impl_t` is a struct of function pointers, pointing to Baloo's callbacks. As shown by the prototype, the middleware supports having a specific `gmw_protocol_impl_t` for the host node.

The rest of this page describes each of Baloo's callbacks in more details.

## 1. The `on_control_slot_post` callback
The `on control slot post()` callback is executed at the end of the control
slot. It is used to process the received control information and prepare for the round.
```c
/**
 * @brief                       Called after sending or receiving/missing
 *                              a schedule/control packet
 * @param in_out_schedule       Pointer to the sent/received control packet.
 * @param sync_event            Event tagging success or failure of control
 *                              packet reception.
 * @param pkt_event             Information on the success or the (source of)
 *                              failure of control packet reception.
 * @return gmw_sync_state_t     Desired middleware state for the coming round.
 */
typedef gmw_sync_state_t (*gmw_on_control_slot_post_callback)(
              gmw_control_t*    in_out_control,
              gmw_sync_event_t  sync_event,
              gmw_pkt_event_t   pkt_event);
```
As shown in the prototype, this callback has three input parameters
- A _pointer to the [control structure](Baloo-control-packet)_ of the middleware layer, which informs the NET layer of the (potentially) new control information that have been received in the control slot.
- A _synchronization event_, which informs the NET layer whether the control packet was successfully received of missed.
- A _packet event_, which informs the NET layer of possible interference during the control slot. This is an advanced feature of Baloo, described in details in its [dedicated page](feat-interference-detect).

The callback allows the user to return the desired `gmw_sync_state_t` for the node in this round; that is, whether the node should be set in the _Bootstrapping_, _Running_, or _Suspended_ state (see the [middleware state machine description](Baloo-state-machine)). This is an advanced feature of Baloo, described in details in its [dedicated page](feat-adv-state-machine).

The default is to return `GMW_DEFAULT` with this callback. The resulting state is then selected according to the [middleware state machine](Baloo-state-machine).

## 2. The `on_slot_pre` callback
on slot pre() is executed before each data slot. It is used to
pass the payload to send to the middleware, if any.
```c
/**
 * @brief                       Called before a data slot to prepare for the
 *                              upcoming communication.
 * @param slot_index            Slot index of the upcoming data slot,
 *                              starting at 0.
 * @param slot_assignee         Node ID of the assigned node to this slot
 *                              (or GMW_SLOT_CONTENTION)
 * @param out_len               Size of the payload to send (if any)
 * @param out_payload           Pointer to the payload to send (if any).
 * @param is_initiator          Helper variable:
 *                              1 if (node_id==slot_assignee), 0 otherwise
 * @param is_contention_slot    Helper variable:
 *                              1 if (GMW_SLOT_CONTENTION==slot_assignee),
 *                              0 otherwise
 * @return gmw_skip_event_t     Flag to inform the middleware if the coming slot
 *                              should be executed or skipped/
 */
typedef gmw_skip_event_t (*gmw_on_slot_pre_callback)(
                      uint8_t   slot_index,
                      uint16_t  slot_assignee,
                      uint8_t*  out_len,
                      uint8_t*  out_payload,
                      uint8_t   is_initiator,
                      uint8_t   is_contention_slot);
```

## 3. The `on_slot_post` callback
on slot post() is executed at the end of each data slot. It is
used to process the received payload, if any.
```c
/**
 * @brief                       Called after a data slot to process the
 *                              received data.
 * @param slot_index            Slot index of the last data slot,
 *                              starting at 0.
 * @param slot_assignee         Node ID of the assigned node to this slot
 *                              (or GMW_SLOT_CONTENTION)
 * @param len                   Size of the received payload (if any)
 * @param payload               Pointer to the received payload (if any).
 * @param is_initiator          Helper variable:
 *                              1 if (node_id==slot_assignee), 0 otherwise
 * @param is_contention_slot    Helper variable:
 *                              1 if (GMW_SLOT_CONTENTION==slot_assignee),
 *                              0 otherwise
 * @param pkt_event             Information on the success or the (source of)
 *                              failure of control packet reception.
 * @return gmw_repeat_event_t   Flag for the middleware to know whether
 *                              the last slot or the whole round should be
 *                              repeated after this slot.
 */
typedef gmw_repeat_event_t (*gmw_on_slot_post_callback)(
                       uint8_t  slot_index,
                       uint16_t slot_assignee,
                       uint8_t  len,
                       uint8_t* payload,
                       uint8_t  is_initiator,
                       uint8_t  is_contention_slot,
                gmw_pkt_event_t pkt_event);
```

## 4. The `on_round_finished` callback
on round finished() is executed at the end of the round. It
is used to do more time consuming state management
or data processing.
```c
/**
 * @brief                       Called after the last slot has been handled
 *                              (i.e., after the last on_slot_post callback).
 * @param pre_post_processes    Pointer to the pre-/post-processes to excute
 *                              after this round and before the next one.
 *                              Set to NULL to disable either process.
 */
typedef void (*gmw_on_round_finish_callback)(
     gmw_pre_post_processes_t* in_out_pre_post_processes);
```

## 5. The `on_bootstrap_timeout` callback
on bootstrap timeout() is executed when a node fails to
bootstrap (i.e., it has listened for some time without re-
ceiving any control packet). This callback allows nodes
to go to sleep and retry bootstrapping later, in order to
save energy.
```c
/**
 * @brief                       Called each time a source node timed out while
 *                              trying to receive a control packet.
 *                              This lets the application layer decide whether
 *                              a node should keep trying to bootstrap.
 * @return                      A time to wait (in ms) until we try again
 *                              to receive a control packet.
 *                              If 0 is returned, we try receiving again right
 *                              away; otherwise, the radio is turned off for the
 *                              returned time.
 */
typedef uint32_t (*gmw_on_bootstrap_timeout_callback)(void);
```


---
Next > [Baloo - Pre- and Post-Processes](Baloo-pre-post-processes)
