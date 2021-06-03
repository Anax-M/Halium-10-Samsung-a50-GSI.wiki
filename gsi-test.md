# This is the Site for the test kernel
- here i document the state of the test kernel
- I will only show here the state, the current error and an link to the latest error!
***
Current State: Unfinished

Latest Log: [click me](https://pastebin.com/EzSQ18Wf)

Latest Error: 

     kernel/sched/rt.c: In function 'rt_rq_util_change':
     kernel/sched/rt.c:2395:42: error: 'struct rt_rq' has no member named 'rq'
      2395 |                 cpufreq_update_util(rt_rq->rq, SCHED_CPUFREQ_RT);
           |                                          ^~
#############################################################################################################

Other Error:

     kernel/sched/rt.c: In function 'update_rt_load_avg':
     kernel/sched/rt.c:639:37: error: 'struct sched_rt_entity' has no member named 'my_q'
       639 | #define entity_is_task(se)      (!se->my_q)
           |                                     ^~