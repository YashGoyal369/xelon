Task : Comprehensive Prompt Documentation

Selected PR: `aio-libs/aiokafka` PR #115 (Fix compacted topics offset handling)

# Repository Context
`aiokafka` is a high-performance, asynchronous client library for Apache Kafka, written in Python and designed to work with the `asyncio` framework. It was created to provide a native solution for Python developers building asynchronous microservices and data streaming applications, replacing the need to wrap synchronous clients in threads. The library supports key Kafka functionalities including producing messages, consuming messages (with consumer groups), and managing client metadata.

**Intended Users:**
The primary users are backend engineers and data engineers developing high-throughput, non-blocking Python applications. These users often leverage frameworks like FastAPI, Aiohttp, or Tornado and require a Kafka client that integrates seamlessly with the async event loop to maintain concurrency.

**Problem Domain:**
The library operates in the domain of **Distributed Event Streaming**. It handles the complexities of the Kafka binary protocol, managing TCP connections to multiple brokers, handling network failures, and ensuring data consistency (at-least-once or exactly-once delivery). A key challenge in this domain is handling the statefulness of consumer groups and the dynamic nature of Kafka topic logs (e.g., rebalancing, log compaction, and retention policies).

# Pull Request Description
This Pull Request introduces a critical reliability fix for consuming from **compacted topics**.

**Specific Changes:**
The PR modifies the consumer's `fetcher` logic to robustly handle `OffsetOutOfRange` errors or "missing offset" scenarios that are specific to compacted topics. In a standard topic, offsets are continuous (1, 2, 3, 4). In a compacted topic, Kafka keeps only the latest value for a key, leading to potentially large gaps in offsets (e.g., 1, 5, 20).

**Why these changes are needed:**
Previous to this change, if the `aiokafka` consumer attempted to fetch an offset that had been deleted due to compaction, the broker would return an error or an empty response that the client didn't handle correctly. This would cause the consumer to crash or get stuck in a loop, unable to progress past the "hole" in the log. This behavior is unacceptable for production systems relying on Kafka for state storage (e.g., loading a cache from a compacted topic).

**Previous vs New Behavior:**
**Previous**: The consumer would encounter a missing offset and likely raise an exception or hang, requiring manual intervention to reset the offset.
**New**: The consumer detects that the requested offset is missing (likely due to compaction) and automatically seeks to the next available valid offset in the log, allowing consumption to continue seamlessly.

# Acceptance Criteria
1. **Seamless Gap Handling**: When the consumer requests an offset `N` that does not exist, but valid offsets `> N` exist, the system must automatically fetch the next available offset without raising an exception.
2. **No Data Loss**: Valid messages existing after a compaction gap must be consumed successfully.
3. **Configurable Reset**: The behavior should respect the `auto_offset_reset` policy (e.g., 'earliest', 'latest') if the offset is completely out of range (i.e., smaller than the Log Start Offset).
4. **Stability**: The consumer must not enter an infinite retry loop when encountering a deleted offset.
5. **Backward Compatibility**: Consumption of standard (non-compacted) topics must remain unaffected and performance must not degrade.

# Edge Cases
1. **Gap at Log End**: The consumer requests an offset that is missing, and there are *no* newer messages yet (the log ends at the gap). The system should wait for new messages rather than erroring.
2. **Snapshot Interaction**: If the consumer is restoring state from a topic that is currently being actively compacted (race condition between fetch and delete).
3. **Invalid Offset Requests**: The consumer requests an offset that is not due to compaction but is genuinely invalid (e.g., negative offset or future offset). The system should distinguish this from compaction gaps.

# Initial Prompt
**Role**: Expert systems engineer specializing in Distributed Systems and Python Asyncio.
**Task**: Implement solid handling for Kafka compacted topics in the `aiokafka` `fetcher` module.
**Context**:
We are working on `aiokafka`, an async Kafka client. Currently, our consumer fails when reading from **compacted topics**. In these topics, older records are deleted, creating non-contiguous offsets (gaps). Our current fetcher implementation expects continuous offsets and crashes or halts when it encounters a gap.

**Objective**:
Modify `aiokafka/consumer/fetcher.py` to handle the `OFFSET_OUT_OF_RANGE` error or empty fetch results gracefully when they are caused by compaction gaps.

**Requirements**:
1. Locate the logic where fetch responses are processed.
2. Implement a check: If a fetch for offset `X` returns an error indicating the offset is missing/out of range, BUT the current Log End Offset is `> X`, this likely indicates a compaction gap (or an expired offset).
3. In this scenario, rather than raising an exception, the fetcher should catch this case and automatically **reset the fetch position** to the next available valid offset provided by the broker (or seek to the nearest valid offset).
4. Ensure this logic interacts correctly with the existing `auto_offset_reset` configuration.
5. Add comprehensive docstrings explaining this behavior.

**Testing Information**:
- You must ensure that standard topic consumption is not broken.
- Consider the edge case where the gap is at the very end of the stream.
- Your code will be tested against a Kafka broker capable of log compaction.

**Output**:
Provide the modified code for `fetcher.py` (and any other necessary files) dealing with the offset handling logic.
