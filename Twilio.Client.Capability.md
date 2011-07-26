# TwilioCapability
## For use with Twilio Client JavaScript SDK

When using Twilio Client in the browser a server-side "capability token" must be generated on the server side to secure all communications between the browser and Twilio. [Learn more about how capability tokens work](http://www.twilio.com/docs/client/capability-tokens).

This library helps generate Twilio Client capability tokens for use in ASP.NET.

## Example
    
    using Twilio;
    var capability = new TwilioCapability("account_sid_here", "auth_token_here");
    capability.AllowIncoming("jenny"); // register for incoming with client name 'jenny'
    capability.AllowOutgoing("AP12345"); // replace with your Application SID
    var token = capability.GenerateToken();
    
Once the token is generated, pass it to your view to use with `Twilio.Device.setup()`. Example:

    <script>
        Twilio.Device.setup("<%:token%>");
        ...
    </script>

## Methods
### AllowIncoming(string clientName)
Adds the incoming capability to the client device with the specified client name. The client name is also used for outbound calls if `AllowOutgoing` is specified.

### AllowOutgoing(string appSid, [object prms])
Adds the outgoing capability to the client device connected to the specified Application SID. Uses the client name from `AllowIncoming` if specified. If optional parameters object is present, requests to the Application will include the specified data as POST parameters.

### GenerateToken([int ttl])
Generates a token to use in your Twilio Client device `setup()` method. If a TTL is present, the token will expire after the specified amount of seconds from the current time. The default TTL is one hour (3600 seconds).