The `insteonplm.messages` module contains the factory method to create an Insteon Message and the Message classes. The `insteonplm.messages` module has the following public methods:

* **create**: Factory method to create a message class from a raw byte string.The `create` method returns a concrete class of the abstract class [`insteonplm.messages.Message`](Message-Class). The `create` method takes the following parameters:
    * **rawdata**: Raw byte string of data usually received from the Insteon Modem (i.e. `IM` class)

* **isComplete**: Tests if the raw byte string is long enough to contain the entire message. The `isComplete` method takes the following parameters:
    * **rawdata**: Raw byte string of data representing the message.

# Sending Device Messages
Message sending from devices is accomplished by calling a device specific action method (e.g. `DimmableSwitch.on()`).  This creates a series of actions that include locking the device to ensure only one command is sent at a time, creating a PLM message for the device, placing the message in the PLM send queue, retransmitting the message on timeout, and finally triggering callbacks when the response arrives.

```python
states/dimmable/DimmableSwitch.on()  #--> EXAMPLE
    on_command = StandardSend(self._address, COMMAND_LIGHT_ON_0X11_NONE, cmd2=0xff)
    The _send_method property is set during state class instantiation
    State._send_method(on_command, DimmableSwitch._on_message_received)
        Device._send_msg()
            Device._send_msg_queue.put_nowait(msg_info)
            asyncio.ensure_future(Device._process_send_queue(), loop=Device._plm.loop)
                Device._process_send_queue()
                    await self._send_msg_lock
                    Device._plm.send_msg(msg, wait_timeout=2)
```

# Receiving Device Responses
`receive_message()` is called for both the PLM ack (`0262`) and the device ack (`0250`).  This is handled by a state machine in `receive_message()` which waits for PLM ack then waits for a device ACK (`_wait_for_direct_ACK`)

```python
Device.receive_message()
    self._wait_for_direct_ACK()
```

# Receiving Asynchronous Device Messages
Each state class registers default call backs for various events that might be received asynchronously.  E.g. 

```python
states/dimmable/DimmableSwitch._register_messages()
    template_on_broadcast = StandardReceive.template(
        commandtuple=COMMAND_LIGHT_ON_0X11_NONE,
        address=self._address,
        target=bytearray([0x00, 0x00, self._group]),
        flags=MessageFlags.template(MESSAGE_TYPE_ALL_LINK_BROADCAST, None))
    self._message_callbacks.add(template_on_broadcast, self._on_message_received)
        self._update_subscribers(msg.cmd2)
```

# Sending PLM Messages
Message sending from the PLM is simply a matter of placing the PLM message in the send queue, then `_get_message_from_send_queue()` is a continuous while loop that picks up that queue and sends the message to the PLM/Hub.

```python
IM.send_msg()
    IM._send_queue.put_nowait(msg_info)
```

# Receiving PLM Messages
`IM._get_message_from_send_queue()`

    This is a while() loop that runs continuously processing messages from the send queue.  It is an async function that blocks waiting for _send_queue.get() to return; then sends the message and finally sleeps for the timeout.

```python
    await IM._send_queue.get()
    await IM._write_message(msg_info)
        IM.transport.write(msg_info.msg.bytes)
        await IM._wait_ack_nak(msg_info.msg)
            with async_timeout.timeout(ACKNAK_TIMEOUT):
                while not is_ack_nak:
                    acknak = await IM._acknak_queue.get()
                    is_ack_nak = IM._msg_is_ack_nak(msg, acknak)
                    is_sent = IM._msg_is_sent(acknak)
    await asyncio.sleep(msg_info.wait_timeout, …)
```

# Asyncio Callbacks

`IM.data_received()`

    This is called by `asyncio.Protocol` when there is data ready from the PLM / Hub.  This uses an `asyncio.Queue()` to first store the data then retrieve for processing.  The asyncio queue decouples receiving from processing to prevent deadlocks.

```python
    IM._buffer.put_nowait(data)
    asyncio.ensure_future(IM._peel_messages_from_buffer(), loop=IM._loop)
    IM._peel_messages_from_buffer()
```

    This is a relatively advanced bit of code that de-serializes the incoming byte stream from the PLM.  It uses the message factory to consume variable length chunks of the incoming stream, converting the stream of bytes into discrete messages.  This work  continues until there is too little data left to parse a complete message.  The remaining buffer is saved for a future run after more data arrives.

```python
    buffer.extend(IM._unpack_buffer())
        IM._unpack_buffer()
            while not self._buffer.empty():
                buffer.extend(self._buffer.get_nowait())
    while worktodo:
        msg = insteonplm.messages.create(buffer)
            msgclass = _get_msg_class(code)
            msg = msgclass.from_raw_message(rawmessage)
        IM._recv_queue.appendleft(msg)
    while worktodo:
        IM._process_recv_queue()
            msg = self._recv_queue.pop()
            callbacks = self._message_callbacks.get_callbacks_from_message(msg)
            if(hasattr(msg, 'isack') or hasattr(msg, 'isnak')):
                self._acknak_queue.put_nowait(msg)
                    unblocks IM._wait_ack_nak() from IM._get_message_from_send_queue()
            if(device): device.receive_message(msg)
            self._loop.call_soon(callback, msg)
```