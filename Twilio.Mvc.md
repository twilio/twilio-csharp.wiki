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

## Deploying to Azure Cloud Service Worker Roles

(thanks to [@MSDP](https://api.github.com/users/MSDP) and [@mikewo](https://api.github.com/users/mikewo) for helping to identify and create work-around for this)

Deploying an application using this library to an Azure Cloud Service Worker Role requires that you create and deploy an additional configuration file containing binding redirect information for `System.Web.Mvc.dll`.

1. Add a new file named `[YourProjectName].dll.config` to your project
2. Change the following properties of the file:

    * Build Action: None
    * Copy to Output Directory: Always
3. Define a new binding redirect in the config file:

        <?xml version="1.0"?>
        <configuration>
          <runtime>
            <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
              <dependentAssembly>
                <assemblyIdentity name="System.Web.Mvc" publicKeyToken="31bf3856ad364e35"/>
                <bindingRedirect 
                  oldVersion="0.0.0.0-[Your Applications System.Web.Mvc Version]" 
                  newVersion="[Your Applications System.Web.Mvc Version]"/>
              </dependentAssembly>
            </assemblyBinding>
          </runtime>
        </configuration>
