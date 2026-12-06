# WindowsRealtimeMonitor — Windows machine monitoring

[All projects](../README.en.md) · [Русский](windows-realtime-monitor.md)

A monitoring system prototype: an agent collects telemetry, a server maintains the latest state, and a desktop dashboard displays machine metrics.

**Technologies:** .NET, WPF, TCP, Protocol Buffers, NVIDIA NVML.

## My role

Project development: the metric collection agent, server component, desktop interface, and validation of measurement accuracy.

## Key decisions

- Background metric collection, with the latest frame held in agent memory.
- TCP/protobuf frame transport between the agent, server, and dashboard.
- NVIDIA metrics obtained through NVML, separating discrete GPU utilization from integrated GPU load.
- A saved recovery checkpoint and instructions for returning to the accepted version.

## Results and stage

The accepted baseline dated May 11, 2026 documents a working local telemetry stream, the WPF interface, and corrected GPU readings on the tested hybrid laptop.

The project is a prototype. The next stage is validation across hardware configurations and measurement of resource overhead.
