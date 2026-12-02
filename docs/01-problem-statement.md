# 01 - Problem Statement

## Objective

Investigate why a legacy Unity-based Android application fails to launch
on modern Android devices.

## Application details

- Application: Temple Run: Oz
- Package: com.disney.TempleRunOz.goo
- Version: 1.7.0
- Version code: 78
- Unity version: 5.3.5f1
- Original target SDK: 22

## Initial symptoms

On the Lenovo Android tablet, the original application installed using
an Android low-target-SDK compatibility bypass but displayed a black
screen during startup.

On the Samsung Galaxy A15, the application encountered a runtime crash
in the Java/JNI bridge.

## Scope

The investigation focused on:

- Android installation compatibility.
- Unity managed-code startup behaviour.
- Java reflection and dynamic proxies.
- JNI callback compatibility.
- APK rebuilding and device testing.

This document describes the observed behaviour, not an official fix
from the original developer.
