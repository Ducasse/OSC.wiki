#Example code of OSCJ basics

```smalltalk
| log receiver sender  sender |

"the OSCJMonitorPresenter is a simple Spec application that displays received OSC messsages"
OSCJMonitorPresenter open.
log := OrderedCollection new.

"--- receiver ---"
receiver := OSCJReceiver new.
(receiver connectToPort: 9001) ifFalse: [ self error: 'cannot bind 9001' ].
receiver onMessage: [ :m | log add: 'MSG ' , m printString ].
receiver addListener: (OSCJBlockListener onBundle: [ :b | log add: 'BUNDLE ' , b printString ]).
receiver registerFormatErrorHandler: [ :bytes | log add: 'BAD ' , bytes size printString , ' bytes' ].
receiver onAddress: '/rotaryknob' do: [ :m |
	log add: 'KNOB -> ' , (m at: 1) float32 printString ].

"--- sender ---"
sender := OSCJSender new.
(sender connectTo: '127.0.0.1' port: 9001) ifFalse: [ self error: 'cannot connect' ].
sender send: '/rotaryknob' with: 0.5.
sender send: '/fader' arguments: { 1. 0.25. 'text' }.
sender send: ((OSCJBundle timeTag: OSCJTimeTag now)
	addElement: (OSCJMessage address: '/a' arguments: { 1 });
	addElement: (OSCJMessage address: '/b' arguments: { 2.5 });
	yourself).
"junk packet to trigger the format error handler"
Socket newUDP sendUDPData: #[1 2 3 4 5] toHost: #[127 0 0 1] port: 9001.

"--- wait for the UDP packets, then clean up ---"
(Delay forMilliseconds: 500) wait.


"print or inspect the log"""
log.

sender send: '//fader' arguments: { 1. 0.25. 'text' }.
sender disconnect.
receiver disconnect.
```