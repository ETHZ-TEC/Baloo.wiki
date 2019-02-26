
---

> This page is currently under construction. At this stage, the information included here has no guarantee of being complete nor correct.

---

Test application showing the per-slot channel hopping feature of the middleware. The decision of hopping or not is randomly taken by the host node and embedded in the control packet (using the `config.channel_hopping_mode` field). Upon reception of the control info, all nodes know which channels they are supposed to use.

On the CC430, setting the radio channel takes 3us. Thus, this can easily be done in the slot post callbacks, in order to switch between every two slots, if one so wishes.