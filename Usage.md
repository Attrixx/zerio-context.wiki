You can easily use zerio-context by using the event "zerio-context:sendMenu"
There are 2 different object types which shown under, there is a header which dont have the params value
and there is also a button which has the values shown under.

The buttons can have both functions and or events as the callback.
The event requires the values "event" and "isServer", where the event value is the event name and isServer 
declares if its an server event or not.
Using an callback just requires a value with the name "callback" which is the function.
Both events and callbacks can use the value "args" which gets passed through both the event and callback

The header is the header and txt is the "description" and is not needed.

EXAMPLE:
```lua
TriggerEvent("zerio-context:sendMenu", {
    -- A HEADER
    {
        header = "Test"
    },
    -- A HEADER AND DESCRIPTION, NOT CLICKABLE SINCE IT LACKS "PARAMS"
    {
        header = "Test",
        txt = "Test 2"
    },
    -- A CLICKABLE BUTTON
    {
        header ="Test",
        txt = "Test",
        params = {
            callback = function(args)
                print(args)
            end,
            event = "EVENTNAME",
            isServer = false,
            args = "give_card"
        }
    }
})
```