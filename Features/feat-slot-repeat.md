
---

> This page is currently under construction. At this stage, the information included here has no guarantee of being complete nor correct.

---


`gmw-test-round-repeat`
**Runs for both cc430 and sky mote** Set the corresponding define in `project-conf.h` and `TARGET` in the project `Makefile`  
Test application showing the round-repeat feature. The slot post callbacks are modified to return a 'repeat event'. This event is used by the middleware to either
* restart the current round (`GMW_EVT_ROUND_REPEAT`)
* re-execute the last slot (`GMW_EVT_SLOT_REPEAT`)

The repetition decision is taken _independently by all nodes_. This is therefore a **dangerous feature** to use: Beware that nodes take their decision in a deterministic and compatible manner. Otherwise, nodes may start executing different schedule, and it is going to be chaos pretty quickly!

The middleware will interrupt the execution of a round if it is repeated too much and overruns (based on the current round period and pre-/post-processing time).  
This feature can be observed by increasing the defined values for `GMW_CONF_T_POSTPROCESS_MIN` and `GMW_CONF_T_PREPROCESS`. For example, the following setting will lead in the rounds being often interrupted by the middleware, but not always:
```
#define GMW_CONF_T_POSTPROCESS_MIN      800 // ms
#define GMW_CONF_T_PREPROCESS           800 // ms
```

In this test app, all slots are contention slots. Source nodes send in each slot with roughly 50% probability. At the last slot of the round, they check how many packets they have sent in this round. If it is at least 10, they stop. If it is less, they pass `GMW_EVT_ROUND_REPEAT` to the middleware layer and repeat the round.  
The host never sends. At the last slot of the round, it checks if it has successfully received at least one packet in the last three slots. If yes, it passes `GMW_EVT_ROUND_REPEAT` to the middleware layer and repeat the round. Otherwise, the round ends as usual.
