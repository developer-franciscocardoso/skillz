---
name: serialization-performance
description: >-
  Reduce CPU, allocation, and wire cost when encoding or decoding API payloads
  while preserving compatibility with existing clients and stored messages.
---

# Optimize serialization

Measure encoding, compression, transport, and decoding separately on small,
typical, and large payloads. Include client decode cost when changing the wire
format. Record bytes and latency at equivalent concurrency and compression.

Compare eliminating intermediate copies with streaming or a supported codec.
Use released consumer versions or representative contract fixtures to check
both directions when protocols must support mixed versions. Exercise precision,
missing versus null values, Unicode, and unknown fields. Verify exact bytes if
a signature or cache key depends on them. Enforce decoded-size limits.

Select by end-to-end results within the compatibility contract. Report where
CPU or memory moved and the payload size at which the preferred option changes.

## Measure streaming at the consumer

Time the first usable decoded record and the last record at the consumer.
Also record time to first byte to expose proxy or codec buffering. Repeat with
a slow reader and cancellation. Compare peak buffered bytes and verify that
the producer stops after cancellation. Choose by the consumer's actual need
for early records or complete results.

## Scope and release evidence

Use this when encoding, decoding, buffering, or transfer dominates. Measure
a representative response before introducing a second wire format.

Replay a sanitized fixture corpus through the shipped producer and oldest
supported consumer. Include malformed, truncated, and over-limit inputs.
Verify bounded rejection and that field selection still excludes restricted
data. Record codec versions, framing, compression settings, corpus digest,
and replay command. Keep the existing format if migration costs exceed the
measured gain under the stated delivery budget.
