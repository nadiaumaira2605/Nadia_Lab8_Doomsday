# 3. Binary Reverse Engineering

The zip file from the mail service contained a PDF ("Project Atlas") and a binary called `SthenoDevTool`. The PDF described an internal spacecraft/missile control system with three components — a Low-Level Controller, a "Main Controller" (handling thrust, direction, temperature, flight plan), and an entertainment system that didn't matter for this lab. It also mentioned that the dev tool connects to a remote development environment, and that any changes pushed through it need to be approved by an admin before going live.

## The Client Is Deliberately Broken

Running the tool in client mode against the real server just prints a banner and immediately fails:

```
./SthenoDevTool -c 192.168.56.105
```

```
Sorry but connecting with the client has been disabled until further notice - admin: Success
```

A quick packet capture with `tcpdump` while running this showed something important: the client sends **zero bytes** to the server before closing the connection. In other words, this "disabled" message is entirely fake and local — the client never actually talks to the server at all. The real server-side logic (confirmed to be listening on port 30109 via `strace -f -e trace=connect`) is still alive and working; I just needed to talk to it myself instead of using the crippled client.

## Setting Up a Safe Test Environment

Rather than experimenting directly against the real target, I ran the same binary in server mode locally on my Kali machine:

```
./SthenoDevTool -s
```

This let me connect to it with plain `nc` and observe behaviour safely, without risking breaking anything on the actual lab server.

## Reversing the Handshake with Ghidra

Since `strings` and `ltrace` weren't giving me the actual comparison logic (the binary is C++ and the handshake check is a `std::string` comparison, not a simple libc call), I installed Ghidra and decompiled the binary properly.

![Ghidra identifying the InitConn global variable](images/06-ghidra-initconn-global.png)

Searching for strings led me to the function handling the handshake. Reading through the decompiled C, the protocol works like this:

1. The client has to send a message containing a specific substring (referenced internally as `InitConn`) — otherwise the server replies with `"Verison Out Of Date"` (the typo is in the original binary, not mine) and drops the connection.
2. If that check passes, the server picks a random number between 2 and 101, builds a random "salt" string, appends a fixed suffix (`"#####"`), and encrypts the whole thing by XOR-ing every byte with that random number — then sends this ciphertext to the client.
3. The client is expected to recover the random number, then reply with its decimal digits, XOR-encrypted the same way.
4. The server decrypts the reply and checks it matches the number it originally picked. If it matches, the handshake succeeds and the server moves on to a login stage.

Since the suffix `"#####"` is always the same five characters, I could recover the XOR key directly: XOR the last 5 bytes of any challenge against `0x23` (the hex value of `#`), and the key falls straight out, since the same key byte must line up for all 5 characters.

## Finding the Real InitConn Value

The harder part was figuring out exactly what text the client is supposed to send first. Ghidra only showed me the symbol name `InitConn`, not its actual string value, because it's a global C++ object that gets built at program startup rather than stored as a fixed string literal in the file.

I installed `gdb` to look at this directly:

```
gdb ./SthenoDevTool
break main
run -c 192.168.56.105
print InitConn
```

![GDB breakpoint hit, confirming InitConn is a live object](images/07-gdb-breakpoint-initconn.png)

GDB didn't know the type (no debug symbols), so I read the object's raw memory instead — a `std::string` is just a pointer, a length, and either a heap pointer or inline buffer:

```
x/3gx &InitConn
```

![Raw memory dump of the InitConn object](images/08-gdb-raw-memory-dump.png)

Decoding the bytes by hand gave me an 8-character string stored inline in the object itself. Printing it directly confirmed it:

![GDB confirming InitConn = "[4.3.01]"](images/09-gdb-string-confirmed.png)

```
InitConn = "[4.3.01]"
```

This looks like a fake version tag, which fits with the "Verison Out Of Date" rejection message perfectly — the real client is presumably supposed to send its version string first, and the server checks for this specific one.

With the handshake fully understood and this value in hand, I was ready to write my own client for this protocol from scratch, which is covered in the next section.
