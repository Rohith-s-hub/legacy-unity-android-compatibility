# Architecture Diagrams

This directory contains original diagrams describing the
Temple Run: Oz Android compatibility investigation.

## Application Compatibility Architecture

Source: [architecture.mmd](architecture.mmd)

The diagram presents two independent investigation paths:

1. Lenovo: Unity managed-code startup failure and the
   Mono.Cecil workaround.
2. Samsung: Android 16 ServiceConnection callback
   incompatibility and the targeted Smali modification.

Both paths lead to separate physical-device launch tests.

The diagram describes the tested investigation workflow.
It does not imply complete application compatibility.
