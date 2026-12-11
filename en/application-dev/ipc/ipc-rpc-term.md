# Glossary
<!--Kit: IPC Kit-->
<!--Subsystem: Communication-->
<!--Owner: @xdx19211@luodonghui0157-->
<!--Designer: @hwzhangchuang-->
<!--Tester: @Lyuxin-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=194c26af9e519a753c291490afc7ab806cd346ed translatedAt=2026-12-11T06:54:04.711Z nl=2 -->

## D

### DeathRecipient

A callback mechanism for subscribing to the lifecycle status of a remote Stub object. After the Proxy registers a callback, the callback is automatically invoked when the process hosting the remote Stub exits or when the SoftBus connection used by RPC is disconnected. This mechanism allows the Proxy to release local proxy objects and related resources.

## I

### Inter Process Communication (IPC)

An intra-device inter-process communication mechanism implemented on top of the Binder driver. IPC follows a client-server model. The client obtains a Proxy for the server, sends requests through the Proxy, and the server-side Stub processes the requests and returns the results. IPC is typically used for background services to provide cross-process API invocation and data transfer within a device.

## P

### Proxy

The client-side object in IPC and RPC. A proxy holds a reference to a remote stub, packs request parameters, sends requests over Binder for IPC or SoftBus for RPC, and receives the result. It hides the communication details so the client can call a remote interface like a local one.

## R

### Remote Procedure Call (RPC)

A cross-device inter-process communication mechanism implemented on top of SoftBus. RPC uses the same client-server architecture and Proxy-Stub model as IPC. It is typically used for distributed scenarios that require remote API invocation and data transfer across devices. Unlike IPC, which communicates only within a device through the Binder driver, RPC communicates across devices through SoftBus.

## S

### Stub

The server-side object in IPC and RPC. A stub receives requests from the proxy, handles them, and returns results. The stub implements the request-handling logic, and the proxy provides the corresponding client-side methods.