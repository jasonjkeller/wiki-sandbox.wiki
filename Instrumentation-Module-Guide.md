# About

This guide details the tools and processes involved with writing Java agent instrumentation modules. Instrumentation modules are designed to collect telemetry data from specific versions of commonly used Java libraries and frameworks by using bytecode weaving to inject New Relic APIs into relevant classes and methods.

https://github.com/newrelic/newrelic-java-agent/blob/main/instrumentation/README.md


## Getting started

The general strategy when instrumenting Java libraries and frameworks is centered around the idea of request being issued and a response being received. Typically, when a request is initiated the instrumentation will begin timing and capturing relevant data about the request. When a response it received and processed the instrumentation will end the timing and capturing relevant data about the response. Not all instrumentation strictly follows this pattern but it is more common than not.

Instrumentation modules can be found at: https://github.com/newrelic/newrelic-java-agent/tree/main/instrumentation



	what things to update

## Java Versions
  Compiling instrumentation to target different versions of Java (toolchains). Limitations (LTS only)

## Instrumentation Jar Files
  False positive with security tools

## Annotations

## Weaver
	Useful annotations (SkipIfPresent)

### Weave Violations
https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-weaver/src/main/resources/com/newrelic/weave/violation

## Instrumentation Verifier

## Async

### Tokens
	API
	AgentBridge.TokenAndRefCount

### Segments
        Arbitrary chunks of async processing
	recording externals (db, http, etc)

## Instrumentation Tests

## Debugging

### Decompiling weave classes
    How to find weaved class files

### Limits of debugger

## Tracers
	Breakdown of different types

## Testing
Instrumentation tests
   Can't write when weaving JDK classes, use combination of AITs and functional tests instead