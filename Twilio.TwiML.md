# Twilio.TwiML
## Notes
Usage examples are for standalone use of TwilioResponse. `string` and `XDocument` output can be easily created. For ASP.NET MVC specific examples, see [[Twilio.Mvc]].

To set attributes the helper uses a syntax very similar to ASP.NET MVC HTML helpers. Verb attributes are set by using an anonymous C# object. Please refer to the [TwiML Documentation](http://www.twilio.com/docs/api/twiml/) for available attributes.

## Basic Usage

    var response = new TwilioResponse();
    response.Play("disclaimer.mp3");
    response.Say("Please leave a message at the beep. Press the star key when finished.");
    response.Record(new { action = "handleRecording.aspx", method = "GET", maxLength = 20, finishOnKey = "*" });
    
    // output XML TwiML generated as string
    var responseString = response.ToString();

    // output XML TwiML generated as XDocument
    var responseDoc = response.ToXDocument();

## Using &lt;Gather&gt; (and chaining verbs with fluent interface)

    var response = new TwilioResponse();
    response.BeginGather(new { action = "example.xml", timeout = 10, method = "GET", finishOnKey = "#", numDigits = 3 })
            .Say("hello")
            .Play("example.mp3")
            .Pause(10)
            .EndGather();

## &lt;Dial&gt; options
### Dial a single number with options

    var response = new TwilioResponse();
    response.Dial("415-123-4567", new { action = "/handleDialCallStatus", method = "GET" });

### Dial a conference room with options

    var response = new TwilioResponse();
    response.DialConference("1234", new { startConferenceOnEnter = false, endConferenceOnExit = true });

### Dial a conference room with room and &lt;Dial&gt; options

    var response = new TwilioResponse();
    response.DialConference("room1",
        new { muted = true, beep = false, waitUrl = "wait.xml", waitMethod = "GET" },  // conference options
        new { timeLimit = 30, action = "http://example.com" }                          // <Dial> options
    );

### Simuldial multiple numbers

    var response = new TwilioResponse();
    response.DialNumbers("+15551111111", "+15552222222", "+15553333333");

## Request validation
To validate a request ([see here](http://www.twilio.com/docs/security)), do the following. For ASP.NET MVC, refer to [[Twilio.MVC]]. **Request validation is not performed on requests to localhost**.

    var validator = new RequestValidator();
    var isValidRequest = validator.IsValidRequest(HttpContext.Current, "Your_Auth_Token");
    // or if your server is behind a proxy or load balancer
    var isValidRequest = validator.IsValidRequest(HttpContext.Current, "Your_Auth_Token", "Your_Public_Url");

## Invalid Attribute Handling
Specifying an invalid attribute will result in the incorrect attribute being discarded.