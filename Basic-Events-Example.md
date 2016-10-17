This sample demonstrates how to register a callback to receive `Event` messages from the DXL fabric. Once the the callback is registered, the sample sends a set number of `Event` messages to the fabric and waits for them all to be received by the callback.

The code for the sample is broken into two main sections.

### Register Callback to Receive Events

The first section is responsible for registering an `EventCallback` for a specific topic. The `add_event_callback()` method by default will also subscribe to the topic.

```python
#
# Register callback and subscribe
#

# Create and add event listener
class MyEventCallback(EventCallback):
    def on_event(self, event):
        with event_count_condition:
            # Print the payload for the received event
            print "Received event: " + event.payload.decode()
            # Increment the count
            event_count[0] += 1
            # Notify that the count was increment
            event_count_condition.notify_all()

# Register the callback with the client
client.add_event_callback(EVENT_TOPIC, MyEventCallback())
```