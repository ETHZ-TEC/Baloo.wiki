
---

> This page is currently under construction. At this stage, the information included here has no guarantee of being complete nor correct.

---

## Objective 
Describe in details the elements of the `gmw_control_t` structure and their intended usage.

## Overall structure

The control packet sent by the host in the control slot plays a key role in Baloo: It is constructed such that if a node receives a control packet from the host, this nodes knows exactly
- how to execute the current communication round, and
- when to wake up for the next round.

It is important to distinguish between the _control structure_ (containing all the sections that we describe in this page), from the _control packet_ payload, which typically consists of a subset of these sections. All nodes locally maintain a copy of theit own control structure, which is getting updated every time a new control packet is received (i.e., at the beginning of each round).

The control packet structure (type `gmw_control_t`) is composed of up to 6 sections.
1. schedule (type `gmw_schedule_t`)
2. config (type `gmw_config_t `)
3. slot_config (type `gmw_slot_config_t `)
4. slot_time_list (array of `uint8_t`)
5. user_bytes (array of `uint8_t`)
6. magic_number (type `uint8_t`)

Let's got through each section and describe their intended purpose. All type definitions and the field usages are implemented and documented in `os/net/mac/gmw/gmw-types.h`

## 1. The schedule section

The schedule section (a struct with type `gmw_schedule_t`) contains generic information about the round schedule, as illustrated below.

[[/0_Ressources/gmw_control_t.png|alt=The schedule section of the Baloo control structure]]

The `time` and `period` fields contain respectively hold the absolute network time and the time interval until the next round. Both variable are expressed as multiple of the same time base (see more details about [different time scales in Baloo](/Baloo-Time-Scales)).

The `time` is **not used by the middleware** to schedule communication in Baloo: Everything is organised based on the relative time from a previous round. In other words, the middleware schedule a future round based on the start time of the current round and the `period` contained in the schedule. 

The `time` field is included in the schedule structure mostly for timestamping purposes (e.g., in a data collection scenario, distributed nodes may use the global time information to timestamp their sensor readings). It is not necessary to the correct behavior of Baloo.

The `n_slots` fields plays has a double role. By default, the schedule is the only compulsory section sent in the control packet (except when using the [static control](/feat-static-control) feature). The three most significant bits of the `n_slots` field are flags that announce which other sections should be included.

[[/0_Ressources/gmw_n_slots.png|alt=Details of the n_slots field in the schedule section]]

- If bit 15 is set, the [configuration](#2.-the-configuration-section) section is included in the control packet,
- If bit 14 is set, the [per-slot configuration](#3.-the-slot-configuration-section) section and the slot time array are included in the control packet,
- If bit 13 is set, the [user byte](#5.-the-user-bytes-section) section is included in the control packet.

The rest of the bits are used to encode the number of slots in the current round (from 0 to a theoretical maximum of 8191 slots).

The `slot` array contains the slot assignment for the round; that is, which node is set as _initiator_ for each slot. This array is sized based on the `GMW_CONF_MAX_SLOTS` macro, which the user can set freely (as long as the control information to send still fits in one packet - read more about this in the [static control](/feat-static-control) feature page).


## 2. The configuration section
## 3. The slot configuration section
## 4. The slot time list section
## 5. The user bytes section
## 6. The magic number section

```
typedef struct __attribute__((packed)) gmw_control {
  gmw_schedule_t schedule;
  gmw_config_t config;
#if GMW_CONF_USE_CONTROL_SLOT_CONFIG
  gmw_slot_config_t   slot_config[GMW_CONF_MAX_SLOTS];
  uint8_t             slot_time_list[GMW_CONTROL_SLOT_CONFIG_TIMELIST_SIZE];
#endif /* GMW_CONF_USE_CONTROL_SLOT_CONFIG */
#if GMW_CONF_CONTROL_USER_BYTES
  uint8_t user_bytes[GMW_CONF_CONTROL_USER_BYTES];
#endif /* GMW_CONF_CONTROL_USER_BYTES */
#if GMW_CONF_USE_MAGIC_NUMBER
  uint8_t magic_number;
#endif /*GMW_CONF_USE_MAGIC_NUMBER*/
} gmw_control_t;
```


---
Next > [Baloo - State-machine](Baloo-state-machine)
