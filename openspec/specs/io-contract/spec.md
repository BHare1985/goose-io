# io-contract Specification

## Purpose

Defines the event loop-neutral contract between an event loop (an event loop) and the libraries and application that run on it, so an async client or server library written once runs on any conforming event loop, whether that event loop is built on readiness (epoll, kqueue) or completion (io_uring, IOCP).

## Requirements

### Requirement: A refused send is always resolved
After a `send` or `send2` on a link has returned `Full`, the link SHALL receive one `Writable` or its `Closed`; it SHALL NOT stay open and silent for ever. A `Writable` SHALL NOT be delivered for a link whose sending has ended by `shutdown_write`, `close` or `reset`, including one the event loop had already queued. Which of `Writable` or `Closed` an event loop gives when the peer goes away is the event loop's choice.

#### Scenario: The write side is shut while a Writable is owed
- **WHEN** a library has been refused with `Full`, the peer reads enough that a `Writable` is owed, and a handler calls `shutdown_write` on the link before that `Writable` is delivered
- **THEN** no `Writable` is delivered for the link, `send` returns `Closed`, and the link still delivers `Data` and `PeerEof` from the peer

#### Scenario: The write side is shut after a refusal
- **WHEN** a library has been refused with `Full` and then calls `shutdown_write` before the peer reads anything
- **THEN** no `Writable` is delivered for the link, even when the peer later reads everything

#### Scenario: The peer closes while a send is refused
- **WHEN** a library has opted in with `set_keep_open_on_eof(link, true)`, has been refused with `Full` because the peer never read, and the peer then closes its end
- **THEN** the link receives one `Writable` or its `Closed` after the peer's close, and does not stay open with neither

#### Scenario: The retry after the peer is gone
- **WHEN** the link of the previous scenario received `Writable` and the library sends again
- **THEN** `send` returns `Sent` or `Closed`, never `Full`, and the link then ends with `Closed`

### Requirement: The contract package is pure Goose
The contract package SHALL consist of Goose source only: no C sources, no `extern` declarations and no build sidecar. Importing it SHALL add no native code to a program. The package SHALL check cleanly with the supported Goose toolchain.

#### Scenario: The package checks cleanly
- **WHEN** the package entry file is checked with the supported Goose toolchain
- **THEN** the check reports no errors

#### Scenario: Nothing native is pulled in
- **WHEN** the package's files are searched for C sources, `extern` declarations and a build sidecar
- **THEN** none are found

### Requirement: The contract exposes no operating-system primitives
Contract types and operations SHALL NOT expose file descriptors, socket address structures, poll masks, or any other operating-system or backend object. Addresses SHALL be text: numeric `ip:port` for IPv4 and `[ip]:port` for IPv6, and, for an event loop that supplies the unix capability, `unix:/path` or `unix:///path`. An IPv6 zone identifier is not part of an address: text that contains one SHALL be treated as malformed.

#### Scenario: A zone identifier is rejected
- **WHEN** a library dials `[fe80::1%eth0]:80`, and listens on it
- **THEN** the dial ends with one `Closed` with reason `ConnectFailed`, and `listen` returns an error of kind `BadAddress`

#### Scenario: An event loop without descriptors conforms
- **WHEN** an event loop that has no file descriptors at all implements the contract in memory
- **THEN** every operation and event of the contract is expressible and the conformance suite runs against it

### Requirement: The contract states its version
The contract SHALL publish its version as a major and minor number, 0.1 for this specification. While the major number is zero, a minor increase MAY change or remove behaviour. From major version one, a minor increase SHALL only add. An event loop SHALL state the contract version it conforms to and the capabilities it supplies.

#### Scenario: A library reads the version
- **WHEN** a program reads the contract's version
- **THEN** it obtains the major and minor numbers of the contract it was built against

### Requirement: Links are generation-checked handles
A link SHALL be a fixed-size handle made of a slot and a generation, valid from the call or event that created it until its `Closed` event has been delivered. An operation on a link whose generation no longer matches SHALL affect no other link and SHALL report the link as closed where it returns a status. A link SHALL be used only on the loop that created it.

#### Scenario: A stale handle cannot reach a reused slot
- **WHEN** a link is closed, its slot is reused by a new link, and a library then calls `send`, `close` or `pause_reading` with the old handle
- **THEN** the new link is unaffected, no bytes are sent on it, and `send` returns `Closed`

#### Scenario: The handle is still valid while Closed is handled
- **WHEN** a handler receives `Closed` for a link and calls `peer_address` with that link before returning
- **THEN** it obtains the link's peer address, and the same call made after the handler has returned obtains an empty value

#### Scenario: An unset handle is recognisably invalid
- **WHEN** a library holds a default-constructed link and asks whether it is valid
- **THEN** the answer is no, and every operation on it has no effect

### Requirement: Events are delivered to one handler, one at a time
An event loop SHALL deliver every event of a loop to the single handler the application supplied, on that loop's thread, one event at a time. An event loop SHALL NOT deliver an event from inside a contract operation: an event caused by an operation called during a handler SHALL be delivered after that handler returns. Operations SHALL be called only on that thread.

#### Scenario: A close does not re-enter the handler
- **WHEN** a handler calls `close` on an open link
- **THEN** `close` returns before that link's `Closed` event is delivered, and the event arrives as a later, separate delivery

#### Scenario: A send that closes the link does not re-enter the handler
- **WHEN** a handler calls `send` on a link whose peer has reset the connection
- **THEN** `send` returns before any `Closed` event is delivered, and the `Closed` event arrives as a later, separate delivery

### Requirement: Link events follow a fixed order
For each link an event loop SHALL deliver at most one `Opened`, before any other event of that link; `Data` events in the order the bytes arrived; at most one `PeerEof`, after every `Data`; and exactly one `Closed`, after which no event for that link is delivered.

#### Scenario: An accepted link
- **WHEN** a peer connects, sends two messages and disconnects
- **THEN** the handler sees `Opened`, then `Data` events carrying the bytes in order, then `Closed`, and nothing further for that link

#### Scenario: A link that never opens
- **WHEN** a dial fails for any reason
- **THEN** the handler sees exactly one `Closed` for that link and never an `Opened`

### Requirement: Listening
`listen(address)` SHALL start accepting TCP connections and return a listener handle, or an error naming its kind and a loop-specific code. Each accepted connection SHALL produce `Opened` carrying the listener's handle. `listener_port(listener)` SHALL return the bound port, including one the system chose for port zero. An event loop that supplies the inspection capability SHALL provide `stop_listening(listener)`, which stops new connections without closing accepted links.

#### Scenario: A connection is accepted
- **WHEN** a library listens on a free port and a peer connects
- **THEN** the handler receives `Opened` with that listener's handle

#### Scenario: The address is taken
- **WHEN** a library listens on a port that is already held exclusively
- **THEN** `listen` returns an error of kind `AddressInUse` with a loop-specific code, and no events follow

#### Scenario: A system-chosen port can be discovered
- **WHEN** a library listens on port zero and asks for the listener's port
- **THEN** it obtains a non-zero port, and a dial to that port on the same address opens a link

#### Scenario: Stopping a listener keeps its links
- **WHEN** a library on an event loop with the inspection capability calls `stop_listening` while a link accepted from that listener is open
- **THEN** new connection attempts are no longer accepted and the open link continues to deliver and send data

### Requirement: Listener handles are never reused
A listener handle SHALL identify one listener for the life of its loop: an event loop SHALL NOT give the same handle to a later listener. An operation on the handle of a listener that has stopped, or on a handle the loop never issued, SHALL have no effect, and `listener_port` SHALL return 0 for it. When an event loop has no unused handle left, `listen` SHALL fail with `NoResources`; it SHALL NOT start again from an old handle. A listener SHALL be used only on the loop that created it.

#### Scenario: A stale listener handle cannot reach a newer listener
- **WHEN** a library on an event loop with the inspection capability stops a listener, listens again on the same address, and then calls `stop_listening` with the first handle
- **THEN** the second listener has a different handle and keeps accepting connections, and `listener_port` of the first handle returns 0

#### Scenario: Handles run out and do not wrap
- **WHEN** an event loop has issued every listener handle it can
- **THEN** the next `listen` returns an error of kind `NoResources` and no listener

### Requirement: A link reports its peer's address
An event loop that supplies the inspection capability SHALL provide `peer_address(link)`, which returns the remote endpoint of an open, write-shut or closing link as numeric text in the form `dial` accepts, and an empty value for a dialling link, for a link whose `Closed` has been delivered, and for a stale or invalid handle. IPv6 text SHALL be lower case with the longest run of two or more zero capabilities written as `::`. The value SHALL be available from the link's `Opened` event until its `Closed` event has been delivered.

#### Scenario: An accepted link names its peer
- **WHEN** a library dials a listener on the same loop and the listening side asks for the peer address of the accepted link
- **THEN** it obtains numeric text whose address part is the dialling side's address

#### Scenario: A dialled link names its target
- **WHEN** a library dials `127.0.0.1` on a listener's port and asks for the peer address after `Opened`
- **THEN** it obtains that address and port as text

#### Scenario: A closed link has no peer address
- **WHEN** a library asks for the peer address of a link after its `Closed` event
- **THEN** it obtains an empty value

#### Scenario: A dialling link has no peer address
- **WHEN** a library asks for the peer address of a link `dial` has just returned
- **THEN** it obtains an empty value

#### Scenario: A closing link still names its peer
- **WHEN** a library calls `close` on an open link and asks for its peer address before the link's `Closed` is delivered
- **THEN** it obtains the same address it obtained while the link was open

### Requirement: Dialling never blocks and always ends in one event
`dial(address, connect_ms)` SHALL start an outbound TCP connection and return a valid link at once. An event loop SHALL NOT resolve host names. The outcome SHALL be `Opened`, or exactly one `Closed` with reason `ConnectFailed` when the address is malformed, the connection is refused or unreachable, the event loop is out of resources, or `connect_ms` elapses. A `connect_ms` of zero SHALL mean the event loop's default. Every event of the link SHALL be delivered after the handler that called `dial` has returned.

#### Scenario: A successful dial
- **WHEN** a library dials a listening address
- **THEN** `dial` returns at once, and an `Opened` event for that link follows

#### Scenario: A refused dial
- **WHEN** a library dials an address nothing listens on
- **THEN** exactly one `Closed` with reason `ConnectFailed` follows and no `Opened`

#### Scenario: A dial that times out
- **WHEN** a library dials an address that never answers with `connect_ms` of 200
- **THEN** exactly one `Closed` with reason `ConnectFailed` follows no earlier than 200 ms after the dial

#### Scenario: A host name is rejected, not resolved
- **WHEN** a library dials `db.example.com:5432`
- **THEN** exactly one `Closed` with reason `ConnectFailed` follows and no name lookup is performed

#### Scenario: No event inside the dial
- **WHEN** a library stores the link `dial` returned in its own state and the dial fails at once
- **THEN** the library's handler has returned from the call that dialled before the `Closed` is delivered

### Requirement: A failed dial says why
A `ConnectFailed` reason SHALL carry a kind: `Refused`, `TimedOut`, `Unreachable`, `Denied`, `NoResources`, `BadAddress` or `Other`. An event loop SHALL report `BadAddress` for text that is not an address of a form it accepts (a numeric address, and `unix:/path` or `unix:///path` where it supplies the unix capability), `TimedOut` when `connect_ms` elapses, and `NoResources` when it has no link left. For every other failure it SHALL translate what its system reports, and report `Other` when it cannot tell. No system error number is part of the reason.

#### Scenario: A malformed address or a host name
- **WHEN** a library dials `not an address`, or `db.example.com:5432`
- **THEN** the `Closed` event's reason is `ConnectFailed` with kind `BadAddress`

#### Scenario: A dial that times out says so
- **WHEN** a library dials an address that never answers with `connect_ms` of 200
- **THEN** the `Closed` event's reason is `ConnectFailed` with kind `TimedOut`

#### Scenario: A refused dial
- **WHEN** a library dials an address nothing listens on
- **THEN** the `Closed` event's reason is `ConnectFailed` with kind `Refused`, or `Other` on an event loop that cannot tell a refusal from other failures

#### Scenario: An event loop out of links
- **WHEN** a library dials while the event loop has no link left
- **THEN** `dial` still returns a valid link and its `Closed` event's reason is `ConnectFailed` with kind `NoResources`

#### Scenario: A library handles every kind
- **WHEN** dials fail with each of the kinds in turn
- **THEN** the example client library treats each as a failed dial, reports the kind, and retries a kind it has no special rule for as it retries `Other`

### Requirement: Received bytes are lent for the duration of the event
A `Data` event SHALL carry a read-only slice of bytes owned by the event loop and valid only until the handler returns. An event loop SHALL have at most one undelivered `Data` event per link and SHALL NOT read further from that link until the handler has returned from it.

#### Scenario: Bytes arrive as a slice
- **WHEN** a peer sends 100 bytes
- **THEN** the handler receives one or more `Data` events whose slices, concatenated in order, are those 100 bytes

#### Scenario: A slow handler holds one buffer
- **WHEN** a peer sends continuously and the handler has not yet returned from a `Data` event
- **THEN** the event loop reads no further bytes from that link until the handler returns

### Requirement: Sending is all or nothing
`send(link, bytes)` SHALL either take every byte and return `Sent`, after which the caller may reuse its memory, or take none and return one of `Full`, `TooLarge`, `NotOpen` or `Closed`. `Sent` means the event loop has taken the bytes, not that the peer has received them. Bytes taken SHALL be transmitted in the order the sends were accepted. A send of zero bytes on an open link SHALL return `Sent`.

#### Scenario: The caller reuses its memory at once
- **WHEN** a library sends from a buffer, receives `Sent`, and overwrites that buffer before its handler returns
- **THEN** the peer receives the bytes as they were when `send` was called

#### Scenario: A small send is accepted
- **WHEN** a library sends 64 bytes on an open, idle link
- **THEN** `send` returns `Sent` and the peer receives those 64 bytes

#### Scenario: A send before the link opens
- **WHEN** a library sends on a dialled link before its `Opened` event
- **THEN** `send` returns `NotOpen` and nothing is queued

#### Scenario: A send after close
- **WHEN** a library calls `close` and then `send` on the same link
- **THEN** `send` returns `Closed` and nothing is queued

### Requirement: Two parts can be sent as one
An event loop that supplies the sizing capability SHALL provide `send2(link, first, second)`, which behaves as one `send` of the two byte ranges joined in that order: both are taken and `Sent` is returned, or neither is taken. Its size for `Full`, `TooLarge` and `send_room` SHALL be the sum of the two lengths.

#### Scenario: A header and a body
- **WHEN** a library calls `send2` with a 20-byte header and a 100-byte body on an open, idle link
- **THEN** `send2` returns `Sent` and the peer receives the 120 bytes in order with nothing between them

#### Scenario: Neither part is taken when both do not fit
- **WHEN** `send_room` is smaller than the two parts together but larger than the first
- **THEN** `send2` returns `Full`, the peer receives none of the first part, and one `Writable` follows once room has opened

### Requirement: Send backpressure is explicit and bounded
An event loop SHALL bound the bytes it holds unsent for each link. `max_send` SHALL report the largest single send it can accept: at least 4096 bytes, one value for the whole loop. A larger send SHALL return `TooLarge`, and one that does not fit now `Full`. The sizing capability's `send_room(link)` SHALL return the bytes a send would accept now, at most `max_send`, and 0 for a link that cannot send.

#### Scenario: An oversized send never fits
- **WHEN** a library sends more than `max_send` bytes in one call
- **THEN** `send` returns `TooLarge` and no `Writable` is delivered for it

#### Scenario: A reader that never reads does not grow memory
- **WHEN** a library keeps offering bytes to a peer that reads nothing, sending only when `send` accepts
- **THEN** the event loop's memory for that link stays within its per-link bound

#### Scenario: No room on a link that cannot send
- **WHEN** a library on an event loop with the sizing capability asks for `send_room` of a link before its `Opened`, after `close`, after `shutdown_write`, or with a stale handle
- **THEN** it obtains 0

### Requirement: Writable follows Full once
After one or more sends on a link have returned `Full`, the event loop SHALL deliver exactly one `Writable` for that link, once each send refused since the link's previous `Writable` would fit on its own (each one, not all of them together). Further refusals before that `Writable` SHALL NOT add `Writable` events; a `Full` after it SHALL lead to another. A link that was never refused with `Full` SHALL receive no `Writable`.

#### Scenario: A full queue is reported and later reopened
- **WHEN** a peer stops reading and a library keeps sending until `send` returns `Full`, and the peer then resumes reading
- **THEN** exactly one `Writable` is delivered for that link, and a following send no larger than `send_room` returns `Sent`

#### Scenario: Several refusals share one Writable
- **WHEN** a library calls `send` three times on a full link and each call returns `Full`
- **THEN** one `Writable` is delivered for the link, not three

#### Scenario: Writable means the refused send fits
- **WHEN** sends of 2000, 1500 and 300 bytes are refused in that order and the peer then reads 1000 bytes at a time
- **THEN** `Writable` is delivered only once `send_room` is at least 2000, and sending the 2000 bytes again returns `Sent`

#### Scenario: A later refusal gets its own Writable
- **WHEN** a library receives `Writable`, sends until `send` returns `Full` again, and the peer reads again
- **THEN** a second `Writable` is delivered

### Requirement: Reading can be paused
`pause_reading(link, true)` SHALL stop `Data` events for the link, except for one that was already received before the call, until `pause_reading(link, false)`. While reading is paused the event loop SHALL NOT read from the link, so the peer experiences backpressure.

#### Scenario: Pause and resume
- **WHEN** a library pauses reading on a link, the peer sends bytes, and the library later resumes reading
- **THEN** no `Data` for bytes received after the pause is delivered while paused, and the bytes are delivered after the resume

### Requirement: Closing
`close(link)` SHALL transmit the bytes already accepted and then end the connection cleanly, without waiting for the peer to finish; on a link that has not opened it SHALL cancel the dial. An event loop that supplies the abort capability SHALL also provide `reset(link)`, which ends the link at once, discarding unsent bytes, so the peer observes an abort. After either call, sends SHALL return `Closed` and the only further event for the link SHALL be exactly one `Closed` with reason `Local`.

#### Scenario: Close after a reply
- **WHEN** a library sends a reply and immediately calls `close`
- **THEN** the peer receives the whole reply, then end of stream, and the handler receives one `Closed` with reason `Local`

#### Scenario: Nothing but Closed after close
- **WHEN** a library calls `close` on a link that is owed a `Writable` and whose peer has just finished sending
- **THEN** the handler receives one `Closed` with reason `Local` for the link and no `Writable`, `PeerEof` or `Data`

#### Scenario: Cancelling a dial
- **WHEN** a library calls `close` on a dialled link before its `Opened` event
- **THEN** the connection attempt is abandoned, no `Opened` is delivered, and one `Closed` follows

#### Scenario: Reset
- **WHEN** a library on an event loop with the abort capability calls `reset` on an open link with bytes still queued
- **THEN** the peer's link ends with reason `PeerReset` and the handler receives one `Closed` with reason `Local` for the reset link

### Requirement: Close does not lose accepted bytes
After `close`, an event loop SHALL hand every byte it has accepted to the transport before it ends the connection. Bytes received from the peer and not yet delivered SHALL NOT cause it to discard accepted bytes. An event loop MAY abandon accepted bytes after a limit of its own when the peer does not take them. `close` does not promise that the peer's application receives or processes the bytes.

#### Scenario: Close with unread input
- **WHEN** a peer has sent bytes the library has not been given yet, and the library sends a reply and calls `close`
- **THEN** the peer still receives the whole reply followed by end of stream, and the library receives no `Data` for the unread bytes

#### Scenario: A peer that never reads
- **WHEN** a library sends, calls `close`, and the peer never reads
- **THEN** the library receives its one `Closed` with reason `Local` no later than the event loop's limit, and the event loop holds nothing for the link after that

### Requirement: Peer end of stream and half-close
When the peer finishes sending, an event loop SHALL send the bytes already accepted and close the link with `PeerClosed`. The half-close capability adds `set_keep_open_on_eof(link, keep)`, `shutdown_write(link)` and `PeerEof`: with keep set the loop SHALL deliver `PeerEof` once, after every `Data`, and keep the link open; `shutdown_write` SHALL end local sending once accepted bytes are out (later sends return `Closed`), and the link SHALL close when the peer has finished too.

#### Scenario: Default behaviour on peer end of stream
- **WHEN** a peer sends a request and shuts down its sending side, and the library has not opted in to keep the link open
- **THEN** bytes the library already sent reach the peer and the handler receives `Closed` with reason `PeerClosed`

#### Scenario: Answering after the peer half-closes
- **WHEN** a library on an event loop with the half-close capability has opted in, the peer half-closes, and the library then sends a reply and calls `shutdown_write`
- **THEN** the handler receives `PeerEof` once after all `Data`, the peer receives the whole reply followed by end of stream, and `Closed` follows

### Requirement: Close reasons are portable
A `Closed` event SHALL carry one of the portable reasons `PeerClosed`, `PeerReset`, `ConnectFailed`, `IdleTimeout`, `HalfCloseTimeout`, `Local`, `Shutdown` or `Error`, or a loop-specific reason carrying a numeric code. An event loop MAY close a link on its own policy at any time. A portable library SHALL handle every reason and SHALL treat a loop-specific reason as it treats `Error`.

#### Scenario: The peer resets the connection
- **WHEN** a peer aborts an open link
- **THEN** the handler receives `Closed` with reason `PeerReset`

#### Scenario: A loop-specific reason reaches a portable library
- **WHEN** an event loop closes a link for a reason outside the portable set
- **THEN** the `Closed` event carries the loop-specific reason and its code, and the example client library handles it as it handles `Error`

### Requirement: Time and ticks
An event loop SHALL expose `now_ms`, a monotonic millisecond clock that never goes backwards, and SHALL deliver a `Tick` carrying that clock at least every 100 ms while the loop runs. `tick_by(at_ms)` SHALL cause a `Tick` at or after `at_ms` to be delivered promptly once the clock reaches `at_ms`. An event loop need keep only the earliest outstanding request, which the first such `Tick` satisfies.

#### Scenario: Regular ticks
- **WHEN** a loop runs for one second of its clock with no link activity
- **THEN** at least ten `Tick` events are delivered and their times never decrease

#### Scenario: A deadline shorter than the tick period
- **WHEN** a library calls `tick_by(now_ms + 20)`
- **THEN** a `Tick` whose time is at or after the requested time is delivered before the next regular 100 ms tick would have been

#### Scenario: Two libraries with different deadlines
- **WHEN** one library requests a tick in 20 ms and another in 50 ms, and each re-requests its own deadline while handling every `Tick`
- **THEN** each library observes a `Tick` at or after its own deadline before the next regular tick after it

### Requirement: End-of-pass notification
An event loop MAY supply the batching capability. One that does SHALL deliver exactly one `PassEnd`, last, in every pass that delivered a link event, and none in a pass of only ticks or nothing: no link event or `Tick` of that pass SHALL follow it, and calls made while handling it SHALL NOT cause a second one. A library SHALL NOT depend on `PassEnd` for correctness: it is for batching only.

#### Scenario: Batching replies
- **WHEN** ten requests on ten links arrive in one pass on an event loop with the batching capability
- **THEN** the handler receives the ten `Data` events and then exactly one `PassEnd`

#### Scenario: PassEnd is last
- **WHEN** one pass delivers a `Tick` and link events on an event loop with the batching capability
- **THEN** `PassEnd` is delivered after all of them, and the application offers it to every library once

#### Scenario: An idle pass
- **WHEN** a pass delivers only a `Tick`
- **THEN** no `PassEnd` is delivered

#### Scenario: A loop without batching
- **WHEN** an event loop does not supply the batching capability
- **THEN** it never delivers `PassEnd`, and every library that sends as it handles each event still works

### Requirement: The application runs and stops the loop
`serve` SHALL run the loop on the calling thread, delivering events to the application's handler, until the loop has stopped. `stop(grace_ms)` SHALL stop every listener at once and make `draining` true. `serve` SHALL return once no link remains, or after `grace_ms`, when the event loop SHALL close each remaining link with reason `Shutdown` and deliver its `Closed` before returning.

#### Scenario: Stop with nothing open
- **WHEN** a handler calls `stop` while no links are open
- **THEN** no further connections are accepted and `serve` returns without waiting for the grace period

#### Scenario: Stop with a link that stays open
- **WHEN** a handler calls `stop` with a grace period of two seconds while one link stays open
- **THEN** `draining` is true for later handlers, the link receives `Closed` with reason `Shutdown` once two seconds of the loop's clock have passed, and `serve` then returns

#### Scenario: Libraries finish and the loop ends early
- **WHEN** a handler calls `stop` with a grace period and every library closes its links on seeing `draining`
- **THEN** `serve` returns as soon as the last `Closed` has been delivered

### Requirement: Draining is the same on every event loop
After `stop`, `listen` SHALL fail and `dial` SHALL still work; a link opened while draining ends with the same grace period and does not extend it. Of several `stop` calls the earliest end of grace SHALL stand. `serve` and `stop` belong to the application: a library SHALL NOT call them. A loop whose `serve` has returned SHALL NOT be run again.

#### Scenario: Listening while draining
- **WHEN** a library calls `listen` after `stop`
- **THEN** `listen` returns an error and no listener

#### Scenario: Dialling while draining
- **WHEN** a library dials a listening address after `stop` with a grace period, to finish work in hand
- **THEN** the link opens, and if it is still open at the end of the grace period it receives `Closed` with reason `Shutdown`

#### Scenario: Stop called twice
- **WHEN** a handler calls `stop` with a grace period of 300 ms and later calls `stop` with a grace period of five seconds
- **THEN** remaining links are closed with reason `Shutdown` 300 ms after the first call

### Requirement: Event loops can be layered
An event loop SHALL be able to wrap another event loop, transforming the bytes of some or all links, and present the same contract to libraries above it. Nothing in the contract SHALL prevent the wrapper from delaying `Opened`, changing the size of what is sent or received, or closing a link with a loop-specific reason. A wrapper SHALL supply at least the capabilities it passes through.

#### Scenario: A transforming wrapper conforms
- **WHEN** a wrapper that alters every byte on the way out and restores it on the way in is placed over a conforming event loop
- **THEN** the conformance suite passes against the wrapper for the capabilities the wrapper supplies, with no change to the suite or to the event loop underneath

#### Scenario: A library cannot tell
- **WHEN** the example client and server libraries run over the wrapper
- **THEN** their tests pass with no change to either library's source

### Requirement: The core is twelve operations and five events
The core operations SHALL be `listen`, `listener_port`, `dial`, `send`, `max_send`, `pause_reading`, `close`, `now_ms`, `tick_by`, `serve`, `stop` and `draining`. The core events SHALL be `Opened`, `Data`, `Writable`, `Closed` and `Tick`. `listener_port` and `pause_reading` are in the core because a suite that runs both ends of every link on one loop cannot otherwise reach a system-chosen port or make a peer that does not read.

#### Scenario: The core is enough for a client
- **WHEN** the example line client is built against an event loop that supplies only the core
- **THEN** the build succeeds and the client's tests pass

### Requirement: Three roles: event loop, library, application
The contract SHALL define an event loop (owns the thread and the sockets, delivers events, performs operations), a library (handles events, calls operations) and an application (the program that runs the event loop and passes events to its libraries). A library SHALL depend only on the contract, never on the types of one event loop. No role SHALL be required to store a callback, allocate from a heap, or call through a function pointer.

#### Scenario: A library runs on two event loops unchanged
- **WHEN** the same library source is built with two different conforming event loops that supply what the library uses
- **THEN** both builds succeed with no change to the library source and no adapter code between the library and either loop

#### Scenario: A library imports no event loop
- **WHEN** the example libraries' sources are inspected
- **THEN** they import the contract and nothing that names a specific event loop

### Requirement: What the contract covers
The contract SHALL cover TCP byte streams over IPv4 and IPv6, stream sockets at a path in the unix capability, ticks and deadlines, and running and stopping one loop, and nothing else. Name resolution, TLS, UDP, files, signals, cross-thread messaging, starting several loops, and joining two links for forwarding SHALL NOT be required of an event loop. Nothing in a capability SHALL be required of an event loop that does not supply the capability.

#### Scenario: IPv6 is covered
- **WHEN** a library listens on `[::1]` and dials that address
- **THEN** the link opens and carries data as an IPv4 link does

#### Scenario: An event loop without extras conforms to the core
- **WHEN** an event loop implements only the operations and events of the core
- **THEN** it passes the core of the conformance suite

### Requirement: A Unix socket path is absolute and bounded
A Unix socket address SHALL be malformed, and so reported as `BadAddress`, when its path is empty, is not absolute, is longer than 103 bytes, holds a NUL byte, or begins with `@` as an abstract name would. An event loop SHALL NOT resolve or normalise a path.

#### Scenario: Malformed paths
- **WHEN** a library on an event loop that supplies the unix capability dials `unix:`, `unix:run/x.sock`, `unix:@name`, and a `unix:` address whose path is 104 bytes long
- **THEN** each dial ends with exactly one `Closed` of reason `ConnectFailed` with kind `BadAddress`

#### Scenario: The longest path
- **WHEN** a library on an event loop that supplies the unix capability listens on a path of 103 bytes and dials it
- **THEN** both links receive `Opened`

### Requirement: unix:///path is a spelling of unix:/path
An event loop that supplies the unix capability SHALL also accept the URL spelling `unix:///path`, and it SHALL name the same path as `unix:/path`, so the two spellings are one endpoint. The path follows `unix://` and SHALL begin with a single `/`: an authority (`unix://host/x`, `unix://x`) and a doubled slash (`unix:////x`) are malformed. The spelling SHALL NOT be decoded or split: `%`, `?` and `#` are bytes of the path. The limit of 103 bytes is on the path.

#### Scenario: The URL spelling names the same path
- **WHEN** a library on an event loop that supplies the unix capability calls `listen("unix:/run/x.sock", tag)` and the same loop calls `dial("unix:///run/x.sock", tag2, 0)`
- **THEN** both links receive `Opened`, and a `listen` on `unix:///run/x.sock` returns an error of kind `AddressInUse`

#### Scenario: An authority or a doubled slash
- **WHEN** a library on an event loop that supplies the unix capability dials `unix://host/x.sock`, `unix://x.sock`, `unix:////x.sock` and `unix://`
- **THEN** each dial ends with exactly one `Closed` of reason `ConnectFailed` with kind `BadAddress`

#### Scenario: Nothing is decoded
- **WHEN** a library listens on `unix:///run/a%20b.sock` and dials `unix:/run/a%20b.sock`
- **THEN** the dial opens, and a dial to `unix:/run/a b.sock` ends with `ConnectFailed` of kind `Refused`

#### Scenario: A held path is held under either spelling
- **WHEN** a library listens on `unix:/run/a.sock`, then on `unix:///run/a.sock`
- **THEN** the second `listen` returns an error of kind `AddressInUse`

### Requirement: A Unix path is held by one listener and has no port
`listen` on a Unix path that an active listener of the same event loop holds SHALL fail with `AddressInUse`, and the path SHALL be free again once its listener is stopped. `listener_port` SHALL return 0 for a listener on a Unix path. A dial to a path nothing listens on SHALL end with `ConnectFailed` of kind `Refused`.

#### Scenario: The path is held
- **WHEN** a library listens on a Unix path that a listener on the same loop holds
- **THEN** `listen` returns an error of kind `AddressInUse` and no events follow

#### Scenario: No port
- **WHEN** a library listens on a Unix path and asks `listener_port`
- **THEN** it obtains 0

#### Scenario: Nothing listens on the path
- **WHEN** a library dials a Unix path nothing listens on
- **THEN** the dial ends with exactly one `Closed` of reason `ConnectFailed` with kind `Refused` and no `Opened`

### Requirement: A Unix link has no peer address text
An event loop that supplies both the unix and the inspection capabilities SHALL return the empty value from `peer_address` for any link made on a Unix path, because `Address` holds a numeric endpoint of at most 56 bytes and the peer of an accepted Unix connection has no name.

#### Scenario: No peer text
- **WHEN** a library on such an event loop listens on a Unix path, dials it, and asks `peer_address` of both links after `Opened`
- **THEN** each value is empty

### Requirement: Slot numbers are dense
An event loop SHALL give a new link a slot freed earlier before it gives a slot it has never used, so that no link's slot is ever as large as the greatest number of links valid at once on that loop, plus the slots the event loop has retired. A slot whose generations are used up MAY be retired and not given again. A library MAY therefore size a table by slot to the event loop's peak, and SHALL NOT assume the bound is its own peak of links.

#### Scenario: Slots are reused before new ones are issued
- **WHEN** a library opens eight links, closes all of them, waits for every `Closed`, and opens eight more
- **THEN** every link of the second eight has a slot below eight

#### Scenario: A reused slot has a new generation
- **WHEN** a slot is reused by a new link
- **THEN** the new link's generation differs from the generation of the link that held it before

#### Scenario: The bound is the loop's peak
- **WHEN** a library keeps two links while other libraries on the same event loop hold 99,999 others, and the library then opens another link
- **THEN** that link's slot may be as high as 99,999, and no link's slot reaches 100,001, not counting retired slots

### Requirement: A slot is freed when its Closed has been handled
A slot SHALL be free for a new link only after every handler of its link's `Closed` event has returned, and not when the event loop queues or generates the event, so that an old link keeps its identity while a library handles its `Closed`.

#### Scenario: A slot is not reused while Closed is handled
- **WHEN** a handler receives `Closed` for a link and opens a new link before it returns
- **THEN** the new link's slot is not the slot of the link being closed

### Requirement: A link map finds state by link
The contract package SHALL offer `LinkMap<T>`, a table of a library's own values keyed by link. `put` SHALL store a value for a valid link, replacing whatever an earlier link of the same slot left. `find` SHALL return a reference to the value for a link that was put and not dropped, and nothing for a link that is invalid, stale, never put, or dropped. `drop` SHALL empty the entry for that link and no other.

#### Scenario: A stale link finds nothing
- **WHEN** a value is put for a link, the link's slot is reused by a new link, and `find` is called with the old link
- **THEN** it returns nothing, and `find` with the new link returns nothing until a value is put for it

#### Scenario: A foreign link finds nothing
- **WHEN** a map holds values for some links and `find` is called with a link it was never given
- **THEN** it returns nothing, whatever the link's slot

#### Scenario: Dropping touches one entry
- **WHEN** values are put for two links and one is dropped
- **THEN** `find` returns nothing for it and still returns the other's value

#### Scenario: A put over a stale entry replaces it
- **WHEN** a value is put for a link, the link's slot is reused by a new link without a `drop`, and a value is put for the new link
- **THEN** `find` with the new link returns the new value and `find` with the old link returns nothing

### Requirement: A reference from a link map stays valid
A reference `find` returned SHALL stay valid across later calls to `put`, and a reference kept past `drop` SHALL read an empty value and is not an entry for any later link.

#### Scenario: Growing does not move values
- **WHEN** a library holds a reference from `find` and puts values for links with higher slots
- **THEN** the reference still reads and writes the same value

#### Scenario: A dropped value is gone
- **WHEN** a value is put for a link, a reference to it is kept, and the link is dropped
- **THEN** the reference reads an empty value and `find` returns nothing for the link

### Requirement: A link map is one loop's helper with a stated cost
A map SHALL be used only with links of the one event loop that created them. `LinkMap` is a helper and not a requirement: a library MAY keep its state any other way. The flat `LinkMap` has memory equal to the event loop's peak slot count times the size of the library's state, and the contract documents that cost.

#### Scenario: One map for each loop
- **WHEN** a library is given links by two event loops
- **THEN** it keeps one map for each loop, and neither map is asked about the other loop's links

### Requirement: A link event is recognised by what the library holds
Every link event SHALL carry its link, and `Opened` the listener that accepted it (none for a dialled link). A library SHALL recognise its own links by what it holds: a dialled link is the one `dial` returned to it, an accepted link is one whose `Opened` names a listener it started, and a later event is one whose link it has state for. `Tick` and `PassEnd` go to every library. An event SHALL carry no value attached by the application or a library.

#### Scenario: An accepted link names its listener
- **WHEN** a library listens twice, a peer connects to the second listener, and the handler receives `Opened`
- **THEN** the event carries the second listener's handle and not the first's

#### Scenario: A dial that fails at once is found by its link
- **WHEN** a library dials a malformed address, keeps the link `dial` returned, and the failure is then delivered
- **THEN** the `Closed` event carries that same link, and the library finds its own state for it

#### Scenario: A dialled link's Opened does not replace its state
- **WHEN** a library stores state for a link `dial` returned, and the link's `Opened` is then delivered
- **THEN** the library finds the state it stored, unchanged, and handles the event

### Requirement: A library claims only the events of links it owns
A library SHALL treat any link event for a link it does not own as not handled, and SHALL report an event as handled only for a link it owns: for `Data`, `Writable`, `PeerEof` and `Closed` a library that has no state for the link reports it as not handled and runs none of its handling, so that the application can offer the event to the next library.

#### Scenario: Two libraries share one loop
- **WHEN** a server library and a client library run on the same loop and a `Data` event arrives for a link that the client library dialled
- **THEN** the server library has no state for that link and reports the event as not handled, and the client library handles it

#### Scenario: Another library's Closed is not handled
- **WHEN** a server library and a client library run on the same loop and a `Closed` arrives for a link that the client library dialled
- **THEN** the server library reports it as not handled and runs none of its close handling, and the client library handles it and drops its state

#### Scenario: Two instances of one library on one loop
- **WHEN** two instances of the same library each listen on their own address on one loop, and a peer connects to the second
- **THEN** only the second instance handles that link's `Opened` and every later event, and the first reports each of them as not handled

### Requirement: A link is in one of five states
A library SHALL be able to tell the state of each of its links from the calls it made and the events it received: dialling (after `dial`, before any event), open (after `Opened`), write-shut (after `shutdown_write` on an open link), closing (after `close` or `reset`, before `Closed`) and ended (after `Closed`, or never issued). An event loop MAY have begun to end a link that its library still sees as open.

#### Scenario: A dialled link moves through the states
- **WHEN** a library dials a listening address, receives `Opened`, calls `close`, and receives `Closed`
- **THEN** the link was dialling until `Opened`, open until `close`, closing until `Closed`, and ended after it

#### Scenario: The event loop ends a link the library sees as open
- **WHEN** the peer of an open link closes its end and the library sends on the link before its `Closed` is delivered
- **THEN** `send` returns `Sent` or `Closed`, and the link's `Closed` event follows whichever it returned

### Requirement: Sending has one result in each link state
`send` and `send2` SHALL return `NotOpen` on a dialling link; `Sent`, `Full` or `TooLarge` on an open link, or `Closed` when the event loop has begun to end it; and `Closed` on a write-shut, closing or ended link. `send_room` SHALL be 0 in every state but open.

#### Scenario: One link in each state
- **WHEN** a library sends 10 bytes on one link while it is dialling, while it is open, after calling `close`, and after its `Closed`
- **THEN** `send` returns `NotOpen`, `Sent`, `Closed` and `Closed` in turn

#### Scenario: Sending on a write-shut link
- **WHEN** a library on an event loop with the half-close capability calls `shutdown_write` on an open link and then sends on it
- **THEN** `send` returns `Closed`, and with the sizing capability `send2` returns `Closed` and `send_room` returns 0

### Requirement: A Closed send result is final
Once `send` or `send2` has returned `Closed` for a link, sending on it SHALL stay ended: every later `send` and `send2` SHALL return `Closed`, `send_room` SHALL return 0, and no `Writable` SHALL be delivered for it. When the library had called none of `shutdown_write`, `close` and `reset` on the link, the result SHALL also mean that the event loop is ending the link, and its `Closed` event SHALL follow with no further call.

#### Scenario: The peer goes away
- **WHEN** a library's `send` returns `Closed` on a link it has neither closed nor shut, after the link's peer closed its end
- **THEN** every later `send` on the link returns `Closed`, no `Writable` is delivered for it, and its `Closed` event follows

#### Scenario: A refused send then a Closed result
- **WHEN** a library is refused with `Full`, and a later send on the same link returns `Closed`
- **THEN** no `Writable` is delivered for the link, and its `Closed` event follows

#### Scenario: After shutdown a Closed result concerns only sending
- **WHEN** a library on an event loop with the half-close capability calls `shutdown_write` on an open link, a send on it returns `Closed`, and the peer then sends bytes and later finishes
- **THEN** the library receives those bytes as `Data`, no `Writable`, and the link's `Closed` only after the peer has finished

### Requirement: Ending a link has one result in each link state
`close` and `reset` on a dialling link SHALL abandon the attempt and lead to one `Closed` with reason `Local` and no `Opened`. On an open or write-shut link they SHALL end it as *Closing* states. On a closing or ended link they SHALL have no effect and SHALL NOT cause a second `Closed`. `shutdown_write` SHALL have an effect only on an open link.

#### Scenario: Close twice
- **WHEN** a library calls `close` on an open link and calls `close` on it again before its `Closed` is delivered
- **THEN** the link receives exactly one `Closed`, with reason `Local`

#### Scenario: Reset a dial in progress
- **WHEN** a library on an event loop with the abort capability calls `reset` on a dialling link
- **THEN** no `Opened` is delivered for it and it receives one `Closed` with reason `Local`

#### Scenario: Shutdown before the link opens
- **WHEN** a library on an event loop with the half-close capability calls `shutdown_write` on a dialling link and the link then opens
- **THEN** a send after `Opened` returns `Sent`: the call had no effect

#### Scenario: Close after shutdown
- **WHEN** a library on an event loop with the half-close capability calls `shutdown_write` on an open link and then `close`
- **THEN** the link receives no further `Data` or `PeerEof` and exactly one `Closed`, with reason `Local`

#### Scenario: Reset after close
- **WHEN** a library on an event loop with the abort capability calls `close` and then `reset` on the same link before its `Closed`
- **THEN** the link receives exactly one `Closed`, with reason `Local`

### Requirement: Pausing takes effect in every live state
`pause_reading` SHALL take effect on a dialling, open or write-shut link, so a link paused before its `Opened` delivers no `Data` until it is resumed. It SHALL have no effect on a closing or ended link.

#### Scenario: Pause before Opened
- **WHEN** a library dials, calls `pause_reading(link, true)` before `Opened`, and the peer sends bytes as soon as the link opens
- **THEN** the library receives `Opened` and no `Data` until it calls `pause_reading(link, false)`, after which the bytes are delivered in order

### Requirement: Keep-open is configured no later than Opened
`set_keep_open_on_eof` SHALL be recorded when called on a dialling link or while handling the link's `Opened`, and the setting SHALL apply from the moment that handler returns. A call made later SHALL have no effect, whether or not the peer has finished. An event loop that observed the peer's end of stream before then SHALL act on it only after the `Opened` handler has returned, as the setting says.

#### Scenario: Keep open set while dialling
- **WHEN** a library on an event loop with the half-close capability calls `set_keep_open_on_eof(link, true)` on a dialling link, and the peer sends bytes and finishes as soon as the link opens
- **THEN** the library receives `Opened`, the `Data`, and one `PeerEof`, and the link stays open for sending

#### Scenario: Keep open set while handling Opened
- **WHEN** a library on an event loop with the half-close capability calls `set_keep_open_on_eof(link, true)` while handling the `Opened` of an accepted link, and the peer sends bytes and finishes
- **THEN** the library receives the `Data` and one `PeerEof`, and the link stays open for sending

#### Scenario: A late call has no effect
- **WHEN** a library on an event loop with the half-close capability calls `set_keep_open_on_eof(link, true)` while handling the link's first `Data`, after its `Opened` handler has returned, and the peer then finishes
- **THEN** no `PeerEof` is delivered and the link receives `Closed` with reason `PeerClosed`

#### Scenario: An end of stream that arrives before Opened is handled
- **WHEN** the peer of a dialled link sends bytes and finishes before the library's `Opened` handler for the link has run, and the library calls `set_keep_open_on_eof(link, true)` in that handler
- **THEN** the library receives the `Data` and one `PeerEof`, and the link stays open for sending

### Requirement: Each operation says how it completes
Every operation SHALL take its effect and give its result when it returns. Only these SHALL have a later notification: `dial` (one `Opened` or `Closed`), `close` and `reset` (one `Closed`), a send refused with `Full` (one `Writable` or `Closed`), `tick_by` (a `Tick` at or after the earliest outstanding request, which may answer several calls), and `stop` (`serve` returning). No other event SHALL report an operation's result.

#### Scenario: Shutdown is complete when it returns
- **WHEN** a library on an event loop with the half-close capability calls `shutdown_write` on an open link and sends on it in the same handler
- **THEN** that send returns `Closed`, and no event is delivered for the link because of the call other than its eventual `Closed`

#### Scenario: Pausing is complete when it returns
- **WHEN** a library calls `pause_reading(link, true)` while handling a `Data` event, and the peer goes on sending
- **THEN** no further `Data` is delivered for the link until it is resumed, and no event reports the pause

#### Scenario: One Tick may answer several requests
- **WHEN** a library calls `tick_by(now_ms + 20)` and `tick_by(now_ms + 50)` in one handler
- **THEN** a `Tick` at or after the earlier time is delivered before the next regular `Tick`, and that one `Tick` may be the only notification for both calls

### Requirement: The invalid link is reserved
The default `Link`, slot 0 and generation 0, SHALL be the one invalid link value of every event loop. No event loop SHALL issue a link with generation 0, and every operation SHALL treat a link of generation 0 as a handle that was never issued.

#### Scenario: No issued link has generation 0
- **WHEN** a loop issues links through `dial` and through accepted connections, reusing slots
- **THEN** every link it issues has a non-zero generation, and `is_valid` is true for each

#### Scenario: The invalid link is never issued
- **WHEN** a library calls `send`, `close` and `pause_reading` with the default `Link`
- **THEN** `send` returns `Closed` and no link of the loop is affected

### Requirement: A slot and generation pair is never issued twice
An event loop SHALL NOT issue a slot and generation pair it has already issued on the same loop. A slot whose generations are used up SHALL be retired, not wrapped. When no slot can be issued, `dial` SHALL fail with `ConnectFailed` of kind `NoResources`.

#### Scenario: Handles in a long run are distinct
- **WHEN** a loop opens and closes several hundred links one after another, so that slots are reused
- **THEN** no two of the links it issued have the same slot and generation

### Requirement: A slot is held until its Closed is delivered
An event loop SHALL NOT issue a link in a slot until the link that held the slot before has had its `Closed` delivered, even with a new generation. A slot therefore names at most one link that has not ended.

#### Scenario: A slot is not reused while its Closed is pending
- **WHEN** a library calls `close` on an open link and dials a new link in the same handler
- **THEN** the new link's slot is not the closed link's slot

### Requirement: A loop is set up, serving, draining or finished
A loop SHALL be set up until `serve` is called, serving until `stop`, draining from `stop` until `serve` returns, and finished afterwards. While set up, operations SHALL work as they do while serving, and the events they cause SHALL be delivered once `serve` runs.

#### Scenario: Listening and dialling before serve
- **WHEN** an application listens on an address and dials it before calling `serve`
- **THEN** no event is delivered before `serve` is called, and `serve` delivers `Opened` for both links

### Requirement: A finished loop does nothing
On a finished loop every operation SHALL return without blocking or delivering an event. `dial` SHALL return the invalid link, issuing no link and starting no connection; this is the one exception to *Dialling never blocks and always ends in one event*. `send` and `send2` SHALL return `Closed`, `send_room` 0, and `listen` SHALL fail with kind `Other`. Every other operation SHALL have no effect, and a second `serve` SHALL return at once.

#### Scenario: Operations after serve returns
- **WHEN** `serve` has returned and the application calls `send` on a link it held, `listen`, `dial`, `close`, `pause_reading`, `tick_by`, `draining` and `now_ms`
- **THEN** `send` returns `Closed`, `listen` returns an error of kind `Other`, `dial` returns a link for which `is_valid` is false, `draining` is true, `now_ms` is no earlier than before, and no call blocks

#### Scenario: Serve a second time
- **WHEN** an application calls `serve` on a finished loop
- **THEN** `serve` returns at once and its handler is never called

### Requirement: A loop belongs to the thread that serves it
An application SHALL make every call to a loop on the thread that calls `serve`, the calls before `serve` included, and SHALL NOT use one loop from two threads. An event loop MAY bind itself to the thread of the first call made to it. No operation of the contract crosses threads.

#### Scenario: Setting up on the serving thread
- **WHEN** the example programs and the conformance suite's entry points are inspected
- **THEN** each one constructs its loop, sets it up and calls `serve` on one thread

### Requirement: The end of the grace period
When the grace period ends, an event loop MAY discard the bytes accepted on a remaining link, including bytes already handed to the transport, and MAY end the connection gracefully or by abort; a library SHALL NOT assume that those bytes reach the peer. A link on which the library called `close` or `reset` before the grace period ended, before or after `stop`, SHALL end with reason `Local`, never `Shutdown`.

#### Scenario: Close, then stop
- **WHEN** a library sends to a peer that has paused reading, calls `close`, and then calls `stop` with a grace period that ends before the peer resumes
- **THEN** the library's link receives one `Closed` with reason `Local`

#### Scenario: Stop, then close during the grace period
- **WHEN** a library calls `stop` with a grace period, then sends to a peer that has paused reading and calls `close` before the grace period ends, and the peer does not resume before it ends
- **THEN** the library's link receives one `Closed` with reason `Local`

### Requirement: Relay joins two links inside the loop
The relay capability SHALL offer `relay(a, b)`. It SHALL join two open links of the loop that are not relayed and return `Started`, after which the loop carries every byte received on one link to the other, in order and in both directions, and delivers no `Data` or `Writable` for either link. It SHALL return `NotOpen` when either link has not opened, `Closed` when either is closing, closed or stale, and `AlreadyRelayed` when either is joined already, and in each case join nothing.

#### Scenario: Bytes cross in both directions
- **WHEN** a library relays two links whose peers each send a message and then end their streams
- **THEN** each peer receives the other's message intact, each link receives one `Closed` with reason `PeerClosed`, and no `Data` was delivered for either link after `relay`

#### Scenario: A link that cannot be relayed
- **WHEN** `relay` is called with a link that is still dialling, a link that is closing, a stale link, or a link already relayed
- **THEN** it returns `NotOpen`, `Closed`, `Closed` or `AlreadyRelayed` respectively and neither link is affected

### Requirement: A relay holds back and ends as a pair
A relay SHALL carry backpressure: a link whose peer does not read SHALL hold the other link's reading back, and the loop's memory for the pair SHALL stay bounded. The end of one link's stream SHALL end the other link's sending after the bytes carried before it, and when both streams have ended each link SHALL receive one `Closed` with reason `PeerClosed`. A reset, an error or a loop limit on either link SHALL end both links, each with one `Closed` and no further event.

#### Scenario: A peer that does not read
- **WHEN** one end of a relayed pair sends a megabyte and the other end's peer never reads
- **THEN** the sending peer is held back, the loop's memory for the pair stays bounded, and `relayed_bytes` reports only the bytes that were carried

#### Scenario: Half-close passes through
- **WHEN** one peer ends its stream and the other peer then sends bytes
- **THEN** the first peer's partner sees the end of stream after the bytes sent before it, the other direction still carries bytes, and the links end when both streams have ended

### Requirement: A failed relay ends with the cause on the link that failed
When a relayed pair ends by a failure, the link where the failure happened SHALL carry its cause: `PeerReset` for a reset by its peer, `Error` for any other failure, `Local` for a limit of the loop's own. The partner SHALL carry `Error` after a reset or an error and `Local` after a limit of the loop's own, and a link SHALL carry `PeerReset` only when its own peer reset.

#### Scenario: A reset ends both links
- **WHEN** one peer of a relayed pair resets its connection
- **THEN** the link of that peer receives one `Closed` with reason `PeerReset`, its partner receives one `Closed` with reason `Error`, no other event is delivered, and the loop holds nothing for either afterwards

#### Scenario: A transport error ends both links
- **WHEN** one link of a relayed pair fails with a transport error
- **THEN** both links receive one `Closed` with reason `Error`

#### Scenario: A loop limit ends both links
- **WHEN** one peer of a relayed pair never reads and the loop's own stall limit is reached
- **THEN** both links receive one `Closed` with reason `Local`

#### Scenario: The kernel gives up on a peer that never reads
- **WHEN** the transport reports a timeout on the link whose peer never reads
- **THEN** that link receives one `Closed` with reason `Error` and its partner one `Closed` with reason `Error`

### Requirement: A relayed link is owned by the relay
The relay capability SHALL offer `relayed_bytes(link)`, which returns the bytes carried from that link to its partner and 0 for a link never relayed or stale. While a link is relayed, `send`, `send2` and `send_room` SHALL return `Closed` and 0, as after `shutdown_write` (the relay owns the sending of the link); `pause_reading`, `set_keep_open_on_eof` and `shutdown_write` SHALL have no effect; and `close` and `reset` SHALL end both links of the pair.

#### Scenario: Sending on a relayed link
- **WHEN** a library calls `send` on a link it has relayed
- **THEN** `send` returns `Closed`, `send_room` returns 0 where the sizing capability is supplied, and the link is not ended on that account

#### Scenario: Closing one end of a relay
- **WHEN** a library calls `close` on one link of a relayed pair
- **THEN** both links end, each with one `Closed`, reason `Local`

#### Scenario: The bytes carried
- **WHEN** 1000 bytes have been carried from one link to its partner
- **THEN** `relayed_bytes` of that link returns 1000

### Requirement: Peek shows unread bytes without consuming them
The peek capability SHALL offer `peek(link)`, which returns the bytes that have arrived on an open link and have not been delivered as `Data`, valid until the handler returns, and consumes nothing. It SHALL return no bytes for a link that is not open or is stale.

#### Scenario: Peek consumes nothing
- **WHEN** a library peeks at a link twice before releasing it
- **THEN** both calls show the same bytes, and the bytes arrive afterwards as `Data` exactly once

#### Scenario: Peek on a stale link
- **WHEN** a library calls `peek` with a link whose `Closed` has been handled
- **THEN** no bytes are returned and nothing else is affected

### Requirement: Peek waits for enough bytes and then releases them
The peek capability SHALL offer `wait_input(link, n)` and the event `Input { link, available }`. With `n` greater than 0 it SHALL withhold `Data` until at least `n` bytes have arrived or the peer's stream has ended and then deliver one `Input`; `Data` SHALL stay withheld until `wait_input(link, 0)`, which SHALL deliver the held bytes unchanged and in order as `Data`. `Input` SHALL carry the number of bytes held and not the bytes: they stay with the loop until `peek` or `relay`.

#### Scenario: Bytes are decided on, then delivered
- **WHEN** a library calls `wait_input(link, 5)`, a peer sends 3 bytes, then 4 more, and the library calls `peek` in the handler of `Input` and then `wait_input(link, 0)`
- **THEN** `Input` is delivered once after the second send, `peek` shows all 7 bytes, and the same 7 bytes then arrive as `Data` in order

#### Scenario: The peer ends before enough bytes
- **WHEN** a library calls `wait_input(link, 100)` and the peer sends 10 bytes and ends its stream
- **THEN** `Input` is delivered with `available` 10, and the library still receives `PeerEof` or `Closed` as the link's settings say after it calls `wait_input(link, 0)`

### Requirement: A link holds a bounded number of unread bytes
A link SHALL hold no more bytes than the loop's bound for a link, a bound every loop SHALL expose as configuration. When the bound is reached the loop SHALL deliver `Input` with `available` equal to the bound even when `n` is larger, and SHALL read no more until the library calls `wait_input(link, 0)` or ends the link.

#### Scenario: The bound is reached
- **WHEN** the loop's bound for a link is 8 bytes, a library calls `wait_input(link, 20)`, and a peer sends 20 bytes
- **THEN** `Input` is delivered with `available` 8, no more bytes are read until the library calls `wait_input(link, 0)` or ends the link, and `peek` shows the 8 bytes

### Requirement: Revoke takes back unsent bytes
The revoke capability SHALL offer `discard_unsent(link)`. It SHALL drop every byte the loop accepted on the link and has not handed to the transport, return how many it dropped, and treat any `Writable` owed to the link as if those bytes had been sent. Bytes already handed to the transport SHALL not be recalled.

#### Scenario: Unsent bytes are dropped
- **WHEN** a library has been refused with `Full` and then calls `discard_unsent`
- **THEN** it receives the number of bytes that were queued, a later `send` of the same size returns `Sent`, and the peer receives only what had been written before the call

### Requirement: A write deadline stops writes at a time
The revoke capability SHALL offer `write_deadline(link, at_ms)`. From the moment the loop's clock is at or after `at_ms` the loop SHALL write no further byte on the link, answer `send` with `Closed`, and end the link with reason `Local`; the clock SHALL be read at each write and not taken from the start of the pass. A later call SHALL replace the deadline, 0 SHALL remove it, and on a relayed link the deadline SHALL bind the relay's writes in both directions.

#### Scenario: Nothing is written after the deadline
- **WHEN** a library sets a write deadline and bytes accepted before it are still queued when the clock reaches it
- **THEN** no byte is written after the deadline, the link ends with reason `Local`, and `send` returns `Closed`

#### Scenario: The deadline is moved
- **WHEN** a library sets a write deadline, then replaces it with a later time before the first passes
- **THEN** writes continue until the later time

### Requirement: Wake delivers a message from another thread
The wake capability SHALL offer `waker()`, `wake(waker, value)` and the event `Woken { value }`. `waker()` SHALL return a fixed-size handle that may be copied to any thread. `wake` SHALL be callable from any thread and SHALL not block, and a wake on a finished loop SHALL have no effect.

#### Scenario: A wake from another thread
- **WHEN** another thread calls `wake(waker, 7)` while the loop is idle
- **THEN** the loop delivers `Woken { value: 7 }` once, promptly, on its own thread

#### Scenario: A wake on a finished loop
- **WHEN** a thread calls `wake` after `serve` has returned
- **THEN** it returns without blocking and no event is delivered

### Requirement: Wakes are delivered in order and lost by no pass
The loop SHALL deliver one `Woken` for each `wake`, on the loop's thread, in the order one thread made them, and SHALL not lose a wake while it is serving or draining. `Woken` SHALL carry no link and SHALL be offered to every library as `Tick` and `PassEnd` are.

#### Scenario: Wakes keep their order
- **WHEN** one thread calls `wake` with 1, 2 and 3
- **THEN** the loop delivers `Woken` with 1, 2 and 3 in that order, and none is lost

### Requirement: Input and Expired are link events and Woken is for every library
`Input` and `Expired` SHALL be link events for the link they name, recognised by a library as it recognises `Data`. `Woken` SHALL carry no link and SHALL be offered to every library, as `Tick` and `PassEnd` are. The `Event` type SHALL grow by these three variants, and a library that matches on `Event` without a catch-all arm SHALL name them to build.

#### Scenario: A library claims only the Input of its own link
- **WHEN** two libraries run on one loop and one calls `wait_input` on its link
- **THEN** the `Input` event is claimed by that library only, and the other treats it as not handled

#### Scenario: A match without a catch-all
- **WHEN** a library matches on `Event` and names neither `Input` nor `Woken` and has no catch-all arm
- **THEN** the build fails and the error names the missing variant

### Requirement: A limit tells the library that a link has run too long in a state
The limits capability SHALL offer `set_limit(link, kind, ms)` and the event `Expired { link, limit }`, with `kind` and `limit` one of `Idle`, `Silent`, `Stalled`, `HalfOpen` and `Age`. With `ms` greater than 0 on an open link the loop SHALL deliver `Expired` with that kind once, when the link has been in the kind's state for `ms` of the loop's clock. A second call for the same kind SHALL replace it, `ms` 0 SHALL turn it off, and the kinds SHALL be independent of one another.

#### Scenario: Two kinds on one link
- **WHEN** a library arms `Idle` with 1000 and `Age` with 60000 on a link and the peer sends nothing
- **THEN** `Expired` with `Idle` is delivered at 1000 ms, and `Expired` with `Age` at 60000 ms if the link is still open

#### Scenario: Replacing and turning off
- **WHEN** a library arms `Idle` with 1000 and then arms it with 5000, or with 0, before 1000 ms have passed
- **THEN** `Expired` is delivered 5000 ms after the second call in the first case and never in the second

### Requirement: Idle, Silent and Age measure quiet and lifetime
`Idle` SHALL run from the last byte read from or written to the link's transport, `Silent` from the last byte read (or from the call or the opening if none), and `Age` from the link's opening, whatever happens on it. A byte a relay carries SHALL count for both links of the pair, and a byte the transport accepts while a send queue drains SHALL count as written.

#### Scenario: Activity moves the due time of Idle
- **WHEN** a peer sends a byte 900 ms after `Idle` was armed with 1000 and then nothing more
- **THEN** `Expired` is delivered 1000 ms after the byte and not before

#### Scenario: A peer that connects and says nothing
- **WHEN** `Silent` is armed with 2000 on an opened link and the peer sends nothing, while the library sends a byte every 500 ms
- **THEN** `Expired` with `Silent` is delivered 2000 ms after the opening and no `Expired` with `Idle` is delivered

#### Scenario: A connection with a lifetime
- **WHEN** `Age` is armed with 10000 and the peer keeps sending throughout
- **THEN** `Expired` with `Age` is delivered 10000 ms after the link opened

#### Scenario: A relayed pair counts as one
- **WHEN** a library relays two links, arms `Idle` on one, and bytes cross only in the other direction every 500 ms
- **THEN** no `Expired` is delivered, and when the bytes stop `Expired` is delivered for the armed link only

### Requirement: Stalled bounds a link whose peer does not read
`Stalled` SHALL run while the loop holds bytes to send on the link, or for a relayed link bytes carried from its partner, and the transport has accepted none; it SHALL run from the moment the bytes began to wait or from the last byte the transport accepted, and SHALL stop when nothing waits.

#### Scenario: A peer that never reads
- **WHEN** a library has queued more than the peer reads and arms `Stalled` with 1000
- **THEN** `Expired` with `Stalled` is delivered 1000 ms after the transport last accepted a byte, even if the peer keeps sending to the library

#### Scenario: A slow reader that keeps reading
- **WHEN** the peer reads a little every 500 ms with `Stalled` armed with 1000 and a large send queued
- **THEN** no `Expired` is delivered while the transport keeps accepting bytes

#### Scenario: Nothing waits
- **WHEN** `Stalled` is armed on a link with nothing to send and the peer sends nothing
- **THEN** no `Expired` with `Stalled` is delivered

#### Scenario: A relayed pair whose one peer never reads
- **WHEN** one peer of a relayed pair never reads and `Stalled` is armed on its link
- **THEN** `Expired` with `Stalled` is delivered for that link after the period

### Requirement: A half-closed link is bounded
`HalfOpen` SHALL run from the end of the peer's stream on a link that stays open (kept open by `set_keep_open_on_eof`, or relayed), whatever bytes cross afterwards; if the stream has ended already it SHALL run from the call.

#### Scenario: A kept-open link that never finishes
- **WHEN** a peer ends its stream, the library keeps the link open and arms `HalfOpen` with 2000, and keeps sending
- **THEN** `Expired` with `HalfOpen` is delivered 2000 ms after the end of the peer's stream although bytes were sent throughout

#### Scenario: A relayed pair left half-open
- **WHEN** a relayed pair's one peer ends its stream and the other never does, with `HalfOpen` armed on one link
- **THEN** `Expired` with `HalfOpen` is delivered for that link after the period

#### Scenario: A link whose stream has not ended
- **WHEN** `HalfOpen` is armed and the peer's stream does not end
- **THEN** no `Expired` with `HalfOpen` is delivered

### Requirement: Expired reports and the library decides
`Expired` SHALL NOT end the link. It SHALL be delivered once for each arming, in the first pass that begins at or after the due time, and never for a link after its `Closed` or for a stale or unopened link. Activity in a pass SHALL move the due time before limits are checked.

#### Scenario: A byte in the pass in which the limit falls due
- **WHEN** a byte arrives in the pass whose clock is the due time of an `Idle` limit
- **THEN** no `Expired` is delivered in that pass

#### Scenario: One event for each arming
- **WHEN** `Expired` has been delivered and the library neither closes the link nor arms again
- **THEN** no further `Expired` is delivered for it

#### Scenario: A closed link
- **WHEN** a library closes a link that has a limit armed
- **THEN** `Closed` is delivered and no `Expired` is delivered for the link afterwards

### Requirement: The peek capability drops held bytes
The peek capability SHALL offer `discard_input(link, n)`, which SHALL drop the first `n` held bytes of an open link that is not relayed, at most as many as `peek` shows, and return how many it dropped; for any other link it SHALL return 0. It SHALL deliver no `Input` and no `Data`, and the bytes after the dropped ones SHALL stay held in order.

#### Scenario: Dropping held bytes
- **WHEN** a library holds 7 bytes with `wait_input`, calls `discard_input(link, 3)` and then `discard_input(link, 100)`
- **THEN** the first call returns 3 and `peek` shows the last 4 bytes, the second returns 4 and `peek` shows none, and no `Input` is delivered by either

### Requirement: A loop declares each capability it supplies
An event loop SHALL declare, for each capability it supplies, that it supplies it, as a fact about the loop's type that is known when a program is built. A loop SHALL NOT declare a capability it does not supply. A loop that declares nothing for a capability SHALL be taken not to supply it. The declaration SHALL NOT be a run-time value. The contract package SHALL offer, for every capability, a query that answers whether a loop supplies it when the program is built.

#### Scenario: A loop that supplies relay
- **WHEN** a program asks at compile time whether an event loop that declares relay supplies relay
- **THEN** the answer is that it does

#### Scenario: A loop that says nothing
- **WHEN** a program asks the same of an event loop that declares nothing about relay, including one written before declarations existed
- **THEN** the answer is that it does not, and the program builds

#### Scenario: Declaration has no run-time cost
- **WHEN** a library that asks about a capability is built against a loop
- **THEN** the program it builds contains only the branch for the loop's answer, and no test of the answer at run time

### Requirement: A declaration agrees with the operations
A loop that declares a capability SHALL supply every operation of that capability with the contract's types. A program that builds a loop whose declaration says it supplies a capability, and passes it to that capability's check or to a library that takes the branch of that capability, SHALL fail to build when an operation is missing, and the error SHALL name the operation.

#### Scenario: A declaration without the operations
- **WHEN** an event loop declares relay but has no `relayed_bytes`, and its root program calls `require_relay`
- **THEN** the build fails and the error names `relayed_bytes`

#### Scenario: A library meets a false declaration
- **WHEN** a library that relays when the loop declares relay is built against a loop that declares relay but has no `relay`
- **THEN** the build fails and the error names `relay`

### Requirement: A library may use a capability optionally
A library SHALL be able to use a capability only when the loop supplies it, branching on the loop's declaration at compile time so that the branch for a capability the loop lacks is not compiled. The library's header SHALL name the capabilities it needs and, separately, those it uses when the loop supplies them. On a loop without the capability it SHALL behave correctly, differing only as its header states.

#### Scenario: A forwarder relays where it can
- **WHEN** the example forwarder is built against the in-memory loop, which supplies relay, and a client sends through it to a backend
- **THEN** the bytes reach the backend, the forwarder receives no `Data` for either link, and `relayed_bytes` counts them

#### Scenario: The same forwarder copies where it must
- **WHEN** the same forwarder source is built against an event loop that supplies only the core
- **THEN** it builds, the bytes reach the backend intact and in order, and the forwarder receives them as `Data` and sends them on

#### Scenario: A header that hides an optional use
- **WHEN** a library calls an operation of a capability inside the branch of its declaration and its header does not name the capability under what it uses when supplied
- **THEN** the inspection of library headers fails and names the library and the capability

### Requirement: A wrapping loop passes on what it declares
An event loop that wraps another SHALL declare a capability only when it supplies that capability itself or passes it through from the loop it wraps, and SHALL declare no capability it does not pass through. A wrapper that passes a capability through SHALL be able to take its declaration from the loop it wraps, so that one wrapper source declares relay over a loop that supplies relay and does not declare it over one that does not.

#### Scenario: A wrapper over a loop with relay
- **WHEN** the test wrapper loop that forwards relay wraps the in-memory loop
- **THEN** a program that asks whether the wrapper supplies relay is told that it does

#### Scenario: The same wrapper over a loop without relay
- **WHEN** the same wrapper wraps the core-only loop
- **THEN** it is told that it does not, and a library that uses relay optionally builds over it and copies

### Requirement: Each capability is checked on its own
For the core and for each capability that has operations, the contract package SHALL offer a compile-time check that names every operation of its part, and the check of a capability SHALL also require the loop's declaration of it. Batching has only an event and unix only an address form, so neither has a check.

#### Scenario: The core check
- **WHEN** an event loop's root program calls the core check
- **THEN** it compiles if the loop supplies every operation of the core with the contract's types, and otherwise the error names the first operation that is missing

#### Scenario: A capability check
- **WHEN** an event loop that supplies and declares the abort capability calls the abort check
- **THEN** it compiles, and an event loop without `reset` calling it gets an error naming `reset`

#### Scenario: A check of a capability with several operations
- **WHEN** an event loop that declares peek but lacks `wait_input` calls `require_peek`
- **THEN** the program fails to build and the error names `wait_input`

#### Scenario: A check on a loop that does not declare the capability
- **WHEN** an event loop that has every operation of relay but no declaration of relay calls `require_relay`
- **THEN** the program fails to build and the error names the relay declaration

### Requirement: A capability added later names its parts in a requirement of its own
A capability added to the contract after the eleven SHALL be named, with its operations, events and address forms, by a requirement of its own, and SHALL have a declaration and a query like every capability. Adding a capability SHALL NOT need a change to a requirement of another capability, so that capabilities can be added independently of one another.

#### Scenario: Two capabilities proposed at once
- **WHEN** two changes each add a capability
- **THEN** neither modifies a requirement the other modifies, and they can be applied in either order

### Requirement: The contract is a core and optional capabilities
The contract SHALL be a core, which every event loop supplies, and optional capabilities, each named with its parts by a requirement of this specification. An event loop MAY supply any capability. A rule of a capability SHALL bind only a loop that supplies it, and a rule of the core SHALL NOT depend on any capability. No capability SHALL replace an operation or event of the core: it adds an operation, an event or an address form beside them.

#### Scenario: A loop that supplies only the core
- **WHEN** an event loop supplies the core and none of the capabilities
- **THEN** it conforms to the core, and a library that uses only the core runs on it unchanged

#### Scenario: A library requires a capability the loop lacks
- **WHEN** a library that calls `send2` without a compile-time branch is built against an event loop that does not supply the sizing capability, or a library that calls `relay` that way is built against one that does not supply the relay capability
- **THEN** the build fails and the error names `send2` or `relay`

#### Scenario: A library uses a capability the loop lacks optionally
- **WHEN** a library that calls `relay` only in the branch taken when the loop declares relay is built against an event loop that does not supply relay
- **THEN** the build succeeds and the library takes its other branch at run time on every link

#### Scenario: An event the loop never delivers
- **WHEN** an event loop does not supply the half-close capability, the peek capability, the wake capability or the limits capability
- **THEN** it never delivers `PeerEof`, `Input`, `Woken` or `Expired`, and a library's handling of those events is never run

#### Scenario: A library that needs no capability runs on a loop that supplies many
- **WHEN** a library that uses only the core is built against a loop that supplies every capability
- **THEN** it builds and behaves as it does on a loop that supplies only the core

### Requirement: Each capability is named by its parts
The capabilities SHALL be half-close (`shutdown_write`, `set_keep_open_on_eof`, `PeerEof`), sizing (`send_room`, `send2`), abort (`reset`), inspection (`peer_address`, `stop_listening`), batching (`PassEnd`), unix (the address form `unix:/path`), relay (`relay`, `relayed_bytes`), peek (`peek`, `wait_input`, `discard_input`, `Input`), revoke (`discard_unsent`, `write_deadline`), wake (`waker`, `wake`, `wake_with`, `Woken`) and limits (`set_limit`, `Expired`).

#### Scenario: An operation that was removed
- **WHEN** a library calls `set_user` or `user`, or passes a tag to `listen` or `dial`
- **THEN** the build fails and the error names the call

### Requirement: The unix capability is the address form unix:/path
An event loop that supplies the unix capability SHALL accept `unix:/path` in `listen` and `dial`, naming a connection-oriented stream socket, with the same operations, events, results and rules as for a TCP address. The capability SHALL add no operation, event or type. An event loop that does not supply it SHALL treat the text as any address it does not accept: `listen` returns an error of kind `BadAddress`, and `dial` ends with one `Closed` of reason `ConnectFailed` with kind `BadAddress`.

#### Scenario: A listener and a dial on a path
- **WHEN** a library on an event loop that supplies the unix capability calls `listen("unix:/run/x.sock", tag)` and the same loop calls `dial("unix:/run/x.sock", tag2, 0)`
- **THEN** the listen succeeds, both links receive `Opened` (the accepted one with the listener's tag and handle, the dialled one with no listener), and bytes sent on one arrive on the other in order

#### Scenario: A failure the system reports uses an existing kind
- **WHEN** a library dials a well-formed path that the system refuses (nothing listens, or access is denied)
- **THEN** the `Closed` event's reason is `ConnectFailed` with the kind the contract already has for that failure (`Refused` or `Denied`, or `Other` when the event loop cannot tell), and no kind specific to Unix sockets exists

#### Scenario: A loop without the capability
- **WHEN** a library calls `dial("unix:/run/x.sock", tag, 0)` or `listen("unix:/run/x.sock", tag)` on an event loop that does not supply the unix capability
- **THEN** the dial ends with exactly one `Closed` of reason `ConnectFailed` with kind `BadAddress` and no `Opened`, and `listen` returns an error of kind `BadAddress`

### Requirement: The name resolution capability is named by its parts
The contract SHALL have an optional capability named name-resolution, made of the operations `resolve`, `resolved_address` and `cancel_resolve`, the event `Resolved`, and the types `Query` and `ResolveStatus`. It SHALL have the declaration `supplies_name_resolution`, the query `has_name_resolution` and the compile-time check `require_name_resolution`, which names every operation of the capability and requires the declaration.

#### Scenario: A loop without the capability
- **WHEN** a library that calls `resolve` without a compile-time branch is built against an event loop that does not declare name-resolution
- **THEN** the build fails and the error names `supplies_name_resolution` or `resolve`

#### Scenario: A library that uses it optionally
- **WHEN** a library that calls `resolve` only in the branch taken when `goose_io::has_name_resolution` is `Supplied` is built against the core-only loop
- **THEN** it builds, and it runs `getaddrinfo` on a thread of its own and receives the addresses through `wake_with`

### Requirement: A lookup ends in one Resolved
`resolve(host, port, timeout_ms)` SHALL return a valid `Query` and deliver exactly one `Resolved` for it, unless it is cancelled, with `status` and `count`. `count` SHALL be above 0 only for `Found`. An empty host, a port outside 0 to 65535, or a finished loop SHALL return an invalid query and deliver nothing.

#### Scenario: A name that exists
- **WHEN** a library resolves a name the system knows
- **THEN** it receives one `Resolved` with `Found` and a count of at least 1

#### Scenario: A name that does not
- **WHEN** a library resolves a name with no addresses
- **THEN** it receives one `Resolved` with `NotFound` and count 0

### Requirement: Resolved addresses are valid while the event is handled
While a `Resolved` with `Found` is handled, `resolved_address(query, i)` for `i` from 0 to `count - 1` SHALL return an address `dial` accepts, with the port given to `resolve`, in the order a client should try them. Outside that handler, or for another `i`, it SHALL return an empty address.

#### Scenario: Dialling a result
- **WHEN** a library dials `resolved_address(query, 0)` in the `Resolved` handler
- **THEN** the dial is to the first address of the result on the given port

#### Scenario: After the handler
- **WHEN** a library calls `resolved_address` in a later pass
- **THEN** it returns an empty address

### Requirement: A lookup is bounded and can be cancelled
A lookup with no result after `timeout_ms` SHALL end with `TimedOut`. `cancel_resolve(query)` SHALL end a lookup with no `Resolved` after it. A lookup still running when the loop finishes SHALL end with `Cancelled` before the loop's last pass.

#### Scenario: A slow name
- **WHEN** a scripted name answers after 5000 ms and the timeout is 1000 ms
- **THEN** `Resolved` arrives with `TimedOut` at 1000 ms on the loop's clock

#### Scenario: A cancelled lookup
- **WHEN** a library cancels a query before its result
- **THEN** no `Resolved` is delivered for it

### Requirement: Dial still takes only addresses
Supplying name resolution SHALL NOT change `dial`: a host name given to `dial` SHALL still close with `ConnectFailed`, `BadAddress`, so resolving is always a step the library asks for.

#### Scenario: A host name to dial
- **WHEN** a library dials `example.test:80` on a loop that supplies name resolution
- **THEN** the link gets `Closed` with `ConnectFailed`, `BadAddress`

### Requirement: The shared listen capability is named by its parts
The contract SHALL have an optional capability named shared-listen, made of the operation `listen_shared(address) -> Listener, ListenError`. It SHALL have the declaration `supplies_shared_listen`, the query `has_shared_listen` and the compile-time check `require_shared_listen`, which names every operation of the capability and requires the declaration.

#### Scenario: A loop without the capability
- **WHEN** a library that calls `listen_shared` without a compile-time branch is built against an event loop that does not declare shared-listen
- **THEN** the build fails and the error names `supplies_shared_listen` or `listen_shared`

#### Scenario: A library that uses it optionally
- **WHEN** a library that calls `listen_shared` only in the branch taken when `goose_io::has_shared_listen` is `Supplied` is built against the core-only loop
- **THEN** it builds, and only one loop listens, and the application uses one loop or hands links off

### Requirement: Shared listeners hold one address together
`listen_shared(address)` SHALL behave as `listen` except that it SHALL succeed while other shared listeners, in the same loop or another loop of the process, hold the address. Each connection to the address SHALL be accepted by exactly one shared listener that holds it.

#### Scenario: Two loops on one port
- **WHEN** two loops of one process each call `listen_shared` on the same address
- **THEN** both succeed and every connection is accepted by one of them, never both

### Requirement: Shared and plain listeners conflict
A `listen` on an address that shared listeners hold SHALL fail with `AddressInUse`, and so SHALL a `listen_shared` on an address a plain listener holds. A `listen_shared` on a unix path SHALL fail with `BadAddress`.

#### Scenario: A plain listen after a shared one
- **WHEN** a loop listens shared on an address and another calls `listen` on it
- **THEN** `listen` fails with `AddressInUse`

### Requirement: A stopped shared listener says what it does with waiting connections
When a shared listener is stopped, the other shared listeners SHALL go on accepting. Connections that were waiting to be accepted by the stopped listener MAY be reset by the system. A loop SHALL document whether it moves them to another listener or resets them.

#### Scenario: One loop of several stops
- **WHEN** one of three loops stops its shared listener
- **THEN** new connections are accepted by the other two
