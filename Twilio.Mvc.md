# Twilio Helpers for ASP.NET MVC

## Returning a TwilioResponse from your controller actions

    using Twilio.TwiML.Mvc;
    // use parameter binding to extract Twilio-submitted parameters
    public ActionResult CallHandler(string From, string To, string CallSid)
    {
        var response = new TwilioResponse();
        response.Say("hello world");

        return new TwiMLResult(response);
    }

## TwilioController and TwiML() helper method
You can inherit from TwilioController to get some additional helper methods.

    using Twilio.TwiML.Mvc;
    public class CallController : TwilioController 
    {
        public ActionResult CallHandler(string From, string To, string CallSid)
        {
            var response = new TwilioResponse();
            response.Say("hello world");           
            return TwiML(response);
        }
    }

## Request Validation Attribute

    using Twilio.TwiML.Mvc;

    [ValidateRequest("Your_Auth_Token")]  // specify here to use for all actions in controller
    public class CallController : TwilioController 
    {
        [ValidateRequest("Your_Auth_Token")]  // specify here to use for only for this action
        public ActionResult CallHandler(string From, string To, string CallSid)
        {
            var response = new TwilioResponse();
            response.Say("hello world");           
            return TwiML(response);
        }
    }