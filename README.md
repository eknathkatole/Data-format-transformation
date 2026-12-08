# Student Marks MQ Flow

This repository contains an IBM App Connect Enterprise (ACE) message flow. It
consumes XML student records from IBM MQ, computes a pass/fail status, and
publishes the computed message to two MQ queues.

## Project contents

- `MY_APP_FLOW/NEW_MSG.msgflow` defines the MQ input, Compute, and MQ output
  nodes and their connections.
- `MY_APP_FLOW/NEW_MSG_Compute.esql` contains the mark threshold and output
  destination logic.
- `samples/student-pass.xml` and `samples/student-fail.xml` are example input
  messages.

## Message behavior

The flow expects an XML message with a mark at:

```text
XMLNSC.StudentDetails.Student.Marks
```

The Compute module sets `OutputRoot.XMLNSC.Result.Status` to `Pass` when the
mark is at least `40`; otherwise it sets the status to `FAIL`. The current ESQL
does not copy the input message to the output, so the computed message contains
the `Result/Status` structure rather than the original student details.

The Compute module sets two output destinations for every message:

- `OUTmq2.LOCAL`
- `OUTmq1.LOCAL`

These are destinations for the same computed message; they are not separate
pass and fail routes. The flow also configures an MQ output queue named
`Falure.local` for failure terminals. That spelling is the exact name in the
flow file and may be a typo; rename it in the ACE Toolkit and provision the
matching queue if a different name is intended.

## Running in ACE

1. Use IBM App Connect Enterprise Toolkit to import this repository as an
   integration project. The included `.project` file identifies the project as
   `NEWapp`.
2. Ensure an IBM MQ queue manager is available and configure the ACE
   integration server to connect to it.
3. Create or configure the queues used by the flow: `INmq1.LOCAL`,
   `OUTmq1.LOCAL`, `OUTmq2.LOCAL`, and `Falure.local`.
4. Build and deploy the `NEW_MSG` flow from `MY_APP_FLOW/NEW_MSG.msgflow`.
5. Put one of the sample XML messages on `INmq1.LOCAL` and inspect the
   computed message on both output queues.

The repository does not include an MQ queue-manager configuration or
environment-specific ACE deployment settings; these must be supplied by the
deployment environment.

## Sample result

An input mark of `72` produces:

```xml
<Result>
  <Status>Pass</Status>
</Result>
```

A mark of `39` produces the same structure with `FAIL` as the status. A mark
of exactly `40` produces `Pass`.
