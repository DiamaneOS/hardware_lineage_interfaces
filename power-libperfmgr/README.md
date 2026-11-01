# ADPF session task profiles

`vendor.powerhal.adpf_task_profiles` selects the optional device scheduler
profiles applied to ADPF session threads. It defaults to `true` and is read once
when the HAL starts, so applying and removing profiles use the same backend.

Devices without the scheduler interface and matching `SCHED_QOS_*` profiles can
set it to `false` in their vendor properties. Session thread registration, PID
control and uclamp voting continue. Power hints and process placement profiles
are configured independently.
