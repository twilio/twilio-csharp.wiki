
<h1>Twilio REST API Wrapper</h1>
<h2>Basic Usage</h2>
    
    var twilio = new TwilioRestClient("AccountSidHere", "AuthTokenHere");
    var call = twilio.InitiateOutboundCall("+15558675309", "+15551112222", "TwiML_URL_Here");
    var sms = twilio.SendSmsMessage("+15558675309", "+15551112222", "Hello world!");

<h2>Documentation Structure</h2>
<h3>
<em style="font-weight:normal;">ReturnType</em> 
MethodName (param1, param2, ...)
</h3>
<p>Description of method.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>					
<tr><th>param1</th><td>parameterType</td><td></td></tr>
<tr><th>param2</th><td>parameterType</td><td>Description of parameter</td></tr>
<tr><th>...</th><td>...</td><td>...</td></tr>
</table>

<h2>Notes</h2>
* Nullable method parameters are optional. Use `null` to specify parameter should be ignored.
* Async methods designed for Windows Phone 7 and Silverlight
* `Get` methods return single instance, `List` methods return zero or more from list resources.

<h2>Methods</h2>
<h3>
<em style="font-weight:normal;">void</em> 
AddApplication (friendlyName, options, callback)
</h3>
<p>Create a new application</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>The friendly name to name the application</td></tr>
<tr><th>options</th><td>ApplicationOptions</td><td>Optional parameters to use when purchasing number</td></tr>
<tr><th>callback</th><td>Action&lt;Application&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Application</em> 
AddApplication (friendlyName, options)
</h3>
<p>Create a new application</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>The friendly name to name the application</td></tr>
<tr><th>options</th><td>ApplicationOptions</td><td>Optional parameters to use when purchasing number</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">IncomingPhoneNumber</em> 
AddIncomingPhoneNumber (options)
</h3>
<p>Purchase/provision a local phone number</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>PhoneNumberOptions</td><td>Optional parameters to use when purchasing number</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
AddIncomingPhoneNumber (options, callback)
</h3>
<p>Purchase/provision a local phone number. Makes a POST request to the IncomingPhoneNumber List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>PhoneNumberOptions</td><td>Optional parameters to use when purchasing number</td></tr>
<tr><th>callback</th><td>Action&lt;IncomingPhoneNumber&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
AddOutgoingCallerId (phoneNumber, friendlyName, callDelay, callback)
</h3>
<p>Adds a new validated CallerID to your account. After making this request, Twilio will return to you a validation code and dial the phone number given to perform validation. The code returned must be entered via the phone before the CallerID will be added to your account.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>phoneNumber</th><td>string</td><td>The phone number to verify. Should be formatted with a '+' and country code e.g., +16175551212 (E.164 format). Twilio will also accept unformatted US numbers e.g., (415) 555-1212, 415-555-1212.</td></tr>
<tr><th>friendlyName</th><td>string</td><td>A human readable description for the new caller ID with maximum length 64 characters. Defaults to a nicely formatted version of the number.</td></tr>
<tr><th>callDelay</th><td>Nullable&lt;int&gt;</td><td>The number of seconds, between 0 and 60, to delay before initiating the validation call. Defaults to 0.</td></tr>
<tr><th>callback</th><td>Action&lt;ValidationRequestResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">ValidationRequestResult</em> 
AddOutgoingCallerId (phoneNumber, friendlyName, callDelay)
</h3>
<p>Adds a new validated CallerID to your account.<br />
After making this request, Twilio will return to you a validation code and dial the phone number given to perform validation.<br />
The code returned must be entered via the phone before the CallerID will be added to your account.<br />
Makes a POST request to an OutgoingCallerIds List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>phoneNumber</th><td>string</td><td>The phone number to verify. Should be formatted with a '+' and country code e.g., +16175551212 (E.164 format). Twilio will also accept unformatted US numbers e.g., (415) 555-1212, 415-555-1212.</td></tr>
<tr><th>friendlyName</th><td>string</td><td>A human readable description for the new caller ID with maximum length 64 characters. Defaults to a nicely formatted version of the number.</td></tr>
<tr><th>callDelay</th><td>Nullable&lt;int&gt;</td><td>The number of seconds, between 0 and 60, to delay before initiating the validation call. Defaults to 0.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
CreateSubAccount (friendlyName, callback)
</h3>
<p>Creates a new subaccount under the authenticated account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>Name associated with this account for your own reference (can be empty string)</td></tr>
<tr><th>callback</th><td>Action&lt;Account&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Account</em> 
CreateSubAccount (friendlyName)
</h3>
<p>Creates a new subaccount under the authenticated account. Makes a POST request to the Account List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>Name associated with this account for your own reference (can be empty string)</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">DeleteStatus</em> 
DeleteApplication (applicationSid)
</h3>
<p>Delete this application. If this application's sid is assigned to any IncomingPhoneNumber resources as a VoiceApplicationSid or SmsApplicationSid it will be removed.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>applicationSid</th><td>string</td><td>The Sid of the number to remove</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
DeleteApplication (applicationSid, callback)
</h3>
<p>Delete this application. If this application's sid is assigned to any IncomingPhoneNumber resources as a VoiceApplicationSid or SmsApplicationSid it will be removed.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>applicationSid</th><td>string</td><td>The Sid of the number to remove</td></tr>
<tr><th>callback</th><td>Action&lt;DeleteStatus&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">DeleteStatus</em> 
DeleteIncomingPhoneNumber (incomingPhoneNumberSid)
</h3>
<p>Remove (deprovision) a phone number from the current account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>incomingPhoneNumberSid</th><td>string</td><td>The Sid of the number to remove</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
DeleteIncomingPhoneNumber (incomingPhoneNumberSid, callback)
</h3>
<p>Remove (deprovision) a phone number from the current account. Makes a DELETE request to an IncomingPhoneNumber Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>incomingPhoneNumberSid</th><td>string</td><td>The Sid of the number to remove</td></tr>
<tr><th>callback</th><td>Action&lt;DeleteStatus&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
DeleteNotification (notificationSid, callback)
</h3>
<p>Deletes a notification from your account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>notificationSid</th><td>string</td><td>The Sid of the notification to delete</td></tr>
<tr><th>callback</th><td>Action&lt;DeleteStatus&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">DeleteStatus</em> 
DeleteNotification (notificationSid)
</h3>
<p>Deletes a notification from your account. Makes a DELETE request to a Notification Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>notificationSid</th><td>string</td><td>The Sid of the notification to delete</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">DeleteStatus</em> 
DeleteOutgoingCallerId (outgoingCallerIdSid)
</h3>
<p>Remove a validated outgoing caller ID from the current account.<br />
Makes a DELETE request to an OutgoingCallerId Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>outgoingCallerIdSid</th><td>string</td><td>The Sid to remove</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
DeleteOutgoingCallerId (outgoingCallerIdSid, callback)
</h3>
<p>Remove a validated outgoing caller ID from the current account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>outgoingCallerIdSid</th><td>string</td><td>The Sid to remove</td></tr>
<tr><th>callback</th><td>Action&lt;DeleteStatus&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
DeleteRecording (recordingSid, callback)
</h3>
<p>Delete the specified recording instance</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to delete</td></tr>
<tr><th>callback</th><td>Action&lt;DeleteStatus&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">DeleteStatus</em> 
DeleteRecording (recordingSid)
</h3>
<p>Delete the specified recording instance. Makes a DELETE request to a Recording Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to delete</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">RestResponse</em> 
Execute (request)
</h3>
<p>Execute a manual REST request</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>request</th><td>RestRequest</td><td>The RestRequest to execute (will use client credentials)</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">T</em> 
Execute&lt;T&gt; (request)
</h3>
<p>Execute a manual REST request</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>request</th><td>RestRequest</td><td>The RestRequest to execute (will use client credentials)</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ExecuteAsync (request, callback)
</h3>
<p>Execute a manual REST request</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>request</th><td>RestRequest</td><td>The RestRequest to execute (will use client credentials)</td></tr>
<tr><th>callback</th><td>Action&lt;RestResponse&gt;</td><td>The callback function to execute when the async request completes</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ExecuteAsync&lt;T&gt; (request, callback)
</h3>
<p>Execute a manual REST request</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>request</th><td>RestRequest</td><td>The RestRequest to execute (will use client credentials)</td></tr>
<tr><th>callback</th><td>Action&lt;T&gt;</td><td>The callback function to execute when the async request completes</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Account</em> 
GetAccount (accountSid)
</h3>
<p>Retrieve the account details for a subaccount. Makes a GET request to an Account Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>accountSid</th><td>string</td><td>The Sid of the subaccount to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetAccount (callback)
</h3>
<p>Retrieve the account details for the currently authenticated account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;Account&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetAccount (accountSid, callback)
</h3>
<p>Retrieve the account details for a subaccount</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>accountSid</th><td>string</td><td>The Sid of the subaccount to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Account&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Account</em> 
GetAccount ()
</h3>
<p>Retrieve the account details for the currently authenticated account. Makes a GET request to an Account Instance resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">Application</em> 
GetApplication (applicationSid)
</h3>
<p>Retrieve the details for an application instance. Makes a GET request to an Application Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>applicationSid</th><td>string</td><td>The Sid of the application to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetApplication (applicationSid, callback)
</h3>
<p>Retrieve the details for an application instance. Makes a GET request to an Application Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>applicationSid</th><td>string</td><td>The Sid of the application to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Application&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetCall (callSid, callback)
</h3>
<p>Returns the single Call resource identified by {CallSid}</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>The Sid of the Call resource to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Call&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Call</em> 
GetCall (callSid)
</h3>
<p>Returns the single Call resource identified by {CallSid}<br />
Makes a GET request to a Call Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>The Sid of the Call resource to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Conference</em> 
GetConference (conferenceSid)
</h3>
<p>Retrieve details for specific conference. Makes a GET request to a Conference Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetConference (conferenceSid, callback)
</h3>
<p>Retrieve details for specific conference</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Conference&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Participant</em> 
GetConferenceParticipant (conferenceSid, callSid)
</h3>
<p>Retrieve a single conference participant by their CallSid. Makes a GET request to a Conference Participant Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call instance</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetConferenceParticipant (conferenceSid, callSid, callback)
</h3>
<p>Retrieve a single conference participant by their CallSid</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call instance</td></tr>
<tr><th>callback</th><td>Action&lt;Participant&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">int</em> 
GetHashCode ()
</h3>
<p></p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetIncomingPhoneNumber (incomingPhoneNumberSid, callback)
</h3>
<p>Retrieve the details for an incoming phone number. Makes a GET request to a IncomingPhoneNumber instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>incomingPhoneNumberSid</th><td>string</td><td>The Sid of the number to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;IncomingPhoneNumber&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">IncomingPhoneNumber</em> 
GetIncomingPhoneNumber (incomingPhoneNumberSid)
</h3>
<p>Retrieve the details for an incoming phone number</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>incomingPhoneNumberSid</th><td>string</td><td>The Sid of the number to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetNotification (notificationSid, callback)
</h3>
<p>Retrieve the details of a specific notification</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>notificationSid</th><td>string</td><td>The Sid of the notification to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Notification&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Notification</em> 
GetNotification (notificationSid)
</h3>
<p>Retrieve the details of a specific notification. Makes a GET request to a Notification Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>notificationSid</th><td>string</td><td>The Sid of the notification to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetOutgoingCallerId (outgoingCallerIdSid, callback)
</h3>
<p>Retrieve the details for an existing validated Outgoing Caller ID entry</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>outgoingCallerIdSid</th><td>string</td><td>The Sid of the entry to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;OutgoingCallerId&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">OutgoingCallerId</em> 
GetOutgoingCallerId (outgoingCallerIdSid)
</h3>
<p>Retrieve the details for an existing validated Outgoing Caller ID entry.<br />
Makes a GET request to an OutgoingCallerId Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>outgoingCallerIdSid</th><td>string</td><td>The Sid of the entry to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Recording</em> 
GetRecording (recordingSid)
</h3>
<p>Retrieve the details for the specified recording instance.<br />
Makes a GET request to a Recording Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetRecording (recordingSid, callback)
</h3>
<p>Retrieve the details for the specified recording instance</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Recording&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">string</em> 
GetRecordingText (recordingSid)
</h3>
<p>Retrieves the transcription text for the specified recording, if it was transcribed.<br />
Makes a GET request to a Recording Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to retreive the transcription for</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetRecordingText (recordingSid, callback)
</h3>
<p>Retrieves the transcription text for the specified recording, if it was transcribed</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to retreive the transcription for</td></tr>
<tr><th>callback</th><td>Action&lt;string&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetSandbox (callback)
</h3>
<p>Returns the Sandbox resource associated with the account identified by {YourAccountSid}. Twilio accounts upgraded prior to February 2010 may not have a Sandbox resource, and in this case you will receive a 404 (Not Found) response.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;Sandbox&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Sandbox</em> 
GetSandbox ()
</h3>
<p>Returns the Sandbox resource associated with the account identified by {YourAccountSid}.<br />
Twilio accounts upgraded prior to February 2010 may not have a Sandbox resource, and in this case you will receive a 404 (Not Found) response.<br />
Makes a GET request to the Sandbox Instance resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetShortCode (shortCodeSid, callback)
</h3>
<p>Retrieve the details for a specific ShortCode instance.<br />
Makes a GET request to a ShortCode Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>shortCodeSid</th><td>string</td><td>The Sid of the ShortCode resource to return</td></tr>
<tr><th>callback</th><td>Action&lt;SmsShortCode&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsShortCode</em> 
GetShortCode (shortCodeSid)
</h3>
<p>Retrieve the details for a specific ShortCode instance.<br />
Makes a GET request to a ShortCode Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>shortCodeSid</th><td>string</td><td>The Sid of the ShortCode resource to return</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetSmsMessage (smsMessageSid, callback)
</h3>
<p>Retrieve the details for a specific SMS message instance</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>smsMessageSid</th><td>string</td><td>The Sid of the message to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;SmsMessage&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsMessage</em> 
GetSmsMessage (smsMessageSid)
</h3>
<p>Retrieve the details for a specific SMS message instance.<br />
Makes a GET request to an SMSMessage Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>smsMessageSid</th><td>string</td><td>The Sid of the message to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsMessageResult</em> 
GetSmsMessages ()
</h3>
<p>Returns a list of SMS messages.<br />
The list includes paging information and is sorted by DateSent, with most recent messages first.<br />
Makes a GET request to the SMSMessage List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">SmsMessageResult</em> 
GetSmsMessages (to, from, dateSent, pageNumber, count)
</h3>
<p>Returns a filtered list of SMS messages. The list includes paging information and is sorted by DateSent, with most recent messages first.<br />
Makes a GET request to the SMSMessages List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>to</th><td>string</td><td>(Optional) The phone number of the message recipient</td></tr>
<tr><th>from</th><td>string</td><td>(Optional) The phone number of the message sender</td></tr>
<tr><th>dateSent</th><td>Nullable&lt;DateTime&gt;</td><td>(Optional) The date the message was sent (GMT)</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>(Optional) The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>(Optional) The number of results to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetTranscription (transcriptionSid, callback)
</h3>
<p>Retrieve the details of a single transcription</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>transcriptionSid</th><td>string</td><td>The Sid of the transcription to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;Transcription&gt;</td><td>Method to call upon completion of request</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Transcription</em> 
GetTranscription (transcriptionSid)
</h3>
<p>Retrieve the details of a single transcription.<br />
Makes a GET request to a Transcription Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>transcriptionSid</th><td>string</td><td>The Sid of the transcription to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">string</em> 
GetTranscriptionText (transcriptionSid)
</h3>
<p>Retrieve the text of a single transcription.<br />
Makes a GET request to a Transcription Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>transcriptionSid</th><td>string</td><td>The Sid of the transcription to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
GetTranscriptionText (transcriptionSid, callback)
</h3>
<p>Retrieve the text of a single transcription</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>transcriptionSid</th><td>string</td><td>The Sid of the transcription to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;string&gt;</td><td>Method to call upon completion of the request</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Type</em> 
GetType ()
</h3>
<p></p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
HangupCall (callSid, style, callback)
</h3>
<p>Hangs up a call in progress.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>The Sid of the call to hang up.</td></tr>
<tr><th>style</th><td>HangupStyle</td><td>'Canceled' will attempt to hangup calls that are queued or ringing but not affect calls already in progress. 'Completed' will attempt to hang up a call even if it's already in progress.</td></tr>
<tr><th>callback</th><td>Action&lt;Call&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Call</em> 
HangupCall (callSid, style)
</h3>
<p>Hangs up a call in progress. Makes a POST request to a Call Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>The Sid of the call to hang up.</td></tr>
<tr><th>style</th><td>HangupStyle</td><td>'Canceled' will attempt to hangup calls that are queued or ringing but not affect calls already in progress. 'Completed' will attempt to hang up a call even if it's already in progress.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
InitiateOutboundCall (from, to, url, statusCallback, callback)
</h3>
<p>Initiates a new phone call.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to use as the caller id. Format with a '+' and country code e.g., +16175551212 (E.164 format). Must be a Twilio number or a valid outgoing caller id for your account.</td></tr>
<tr><th>to</th><td>string</td><td>The number to call formatted with a '+' and country code e.g., +16175551212 (E.164 format). Twilio will also accept unformatted US numbers e.g., (415) 555-1212, 415-555-1212.</td></tr>
<tr><th>url</th><td>string</td><td>The fully qualified URL that should be consulted when the call connects. Just like when you set a URL for your inbound calls. URL should return TwiML.</td></tr>
<tr><th>statusCallback</th><td>string</td><td>A URL that Twilio will request when the call ends to notify your app.</td></tr>
<tr><th>callback</th><td>Action&lt;Call&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
InitiateOutboundCall (from, to, url, callback)
</h3>
<p>Initiates a new phone call.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to use as the caller id. Format with a '+' and country code e.g., +16175551212 (E.164 format). Must be a Twilio number or a valid outgoing caller id for your account.</td></tr>
<tr><th>to</th><td>string</td><td>The number to call formatted with a '+' and country code e.g., +16175551212 (E.164 format). Twilio will also accept unformatted US numbers e.g., (415) 555-1212, 415-555-1212.</td></tr>
<tr><th>url</th><td>string</td><td>The fully qualified URL that should be consulted when the call connects. Just like when you set a URL for your inbound calls. URL should return TwiML.</td></tr>
<tr><th>callback</th><td>Action&lt;Call&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Call</em> 
InitiateOutboundCall (from, to, url, statusCallback)
</h3>
<p>Initiates a new phone call. Makes a POST request to the Calls List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to use as the caller id. Format with a '+' and country code e.g., +16175551212 (E.164 format). Must be a Twilio number or a valid outgoing caller id for your account.</td></tr>
<tr><th>to</th><td>string</td><td>The number to call formatted with a '+' and country code e.g., +16175551212 (E.164 format). Twilio will also accept unformatted US numbers e.g., (415) 555-1212, 415-555-1212.</td></tr>
<tr><th>url</th><td>string</td><td>The fully qualified URL that should be consulted when the call connects. Just like when you set a URL for your inbound calls. URL should return TwiML.</td></tr>
<tr><th>statusCallback</th><td>string</td><td>A URL that Twilio will request when the call ends to notify your app.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Call</em> 
InitiateOutboundCall (options)
</h3>
<p>Initiates a new phone call. Makes a POST request to the Calls List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>CallOptions</td><td>Call settings. Only properties with values set will be used.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
InitiateOutboundCall (options, callback)
</h3>
<p>Initiates a new phone call.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>CallOptions</td><td>Call settings. Only properties with values set will be used.</td></tr>
<tr><th>callback</th><td>Action&lt;Call&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Call</em> 
InitiateOutboundCall (from, to, url)
</h3>
<p>Initiates a new phone call. Makes a POST request to the Calls List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to use as the caller id. Format with a '+' and country code e.g., +16175551212 (E.164 format). Must be a Twilio number or a valid outgoing caller id for your account.</td></tr>
<tr><th>to</th><td>string</td><td>The number to call formatted with a '+' and country code e.g., +16175551212 (E.164 format). Twilio will also accept unformatted US numbers e.g., (415) 555-1212, 415-555-1212.</td></tr>
<tr><th>url</th><td>string</td><td>The fully qualified URL that should be consulted when the call connects. Just like when you set a URL for your inbound calls. URL should return TwiML.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">bool</em> 
KickConferenceParticipant (conferenceSid, callSid)
</h3>
<p>Remove a caller from a conference. Makes a DELETE request to a Conference Participant Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call to remove</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
KickConferenceParticipant (conferenceSid, callSid, callback)
</h3>
<p>Remove a caller from a conference</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call to remove</td></tr>
<tr><th>callback</th><td>Action&lt;bool&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">ApplicationResult</em> 
ListApplications ()
</h3>
<p>List applications on current account</p>
<hr />
<h3>
<em style="font-weight:normal;">ApplicationResult</em> 
ListApplications (friendlyName, pageNumber, count)
</h3>
<p>List applications on current account with filters</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>Optional friendly name to match</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>Page number to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many results to return</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListApplications (friendlyName, pageNumber, count, callback)
</h3>
<p>List applications on current account with filters</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>Optional friendly name to match</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>Page number to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many results to return</td></tr>
<tr><th>callback</th><td>Action&lt;ApplicationResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListApplications (callback)
</h3>
<p>List applications on current account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;ApplicationResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListAvailableLocalPhoneNumbers (isoCountryCode, options, callback)
</h3>
<p>Search available local phone numbers</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>isoCountryCode</th><td>string</td><td>Two-character ISO country code (US or CA)</td></tr>
<tr><th>options</th><td>AvailablePhoneNumberListRequest</td><td>Search filter options. Only properties with values set will be used.</td></tr>
<tr><th>callback</th><td>Action&lt;AvailablePhoneNumberResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">AvailablePhoneNumberResult</em> 
ListAvailableLocalPhoneNumbers (isoCountryCode, options)
</h3>
<p>Search available local phone numbers. Makes a GET request to the AvailablePhoneNumber List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>isoCountryCode</th><td>string</td><td>Two-character ISO country code (US or CA)</td></tr>
<tr><th>options</th><td>AvailablePhoneNumberListRequest</td><td>Search filter options. Only properties with values set will be used.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">AvailablePhoneNumberResult</em> 
ListAvailableTollFreePhoneNumbers (isoCountryCode)
</h3>
<p>Search available toll-free phone numbers.  Makes a GET request to the AvailablePhoneNumber List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>isoCountryCode</th><td>string</td><td>Two-character ISO country code (US or CA)</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">AvailablePhoneNumberResult</em> 
ListAvailableTollFreePhoneNumbers (isoCountryCode, contains)
</h3>
<p>Search available toll-free phone numbers.  Makes a GET request to the AvailablePhoneNumber List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>isoCountryCode</th><td>string</td><td>Two-character ISO country code (US or CA)</td></tr>
<tr><th>contains</th><td>string</td><td>Value to use when filtering search. Accepts numbers or characters.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListAvailableTollFreePhoneNumbers (isoCountryCode, callback)
</h3>
<p>Search available toll-free phone numbers</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>isoCountryCode</th><td>string</td><td>Two-character ISO country code (US or CA)</td></tr>
<tr><th>callback</th><td>Action&lt;AvailablePhoneNumberResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListAvailableTollFreePhoneNumbers (isoCountryCode, contains, callback)
</h3>
<p>Search available toll-free phone numbers</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>isoCountryCode</th><td>string</td><td>Two-character ISO country code (US or CA)</td></tr>
<tr><th>contains</th><td>string</td><td>Value to use when filtering search. Accepts numbers or characters.</td></tr>
<tr><th>callback</th><td>Action&lt;AvailablePhoneNumberResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">CallResult</em> 
ListCalls ()
</h3>
<p>Returns a paged list of phone calls made to and from the account.<br />
Sorted by DateUpdated with most-recent calls first.<br />
Makes a GET request to the Calls List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListCalls (callback)
</h3>
<p>Returns a paged list of phone calls made to and from the account.<br />
Sorted by DateUpdated with most-recent calls first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;CallResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">CallResult</em> 
ListCalls (options)
</h3>
<p>Returns a paged list of phone calls made to and from the account.<br />
Sorted by DateUpdated with most-recent calls first.<br />
Makes a GET request to the Calls List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>CallListRequest</td><td>List filter options. If an property is set the list will be filtered by that value.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListCalls (options, callback)
</h3>
<p>Returns a paged list of phone calls made to and from the account.<br />
Sorted by DateUpdated with most-recent calls first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>CallListRequest</td><td>List filter options. If an property is set the list will be filtered by that value.</td></tr>
<tr><th>callback</th><td>Action&lt;CallResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListConferenceParticipants (conferenceSid, muted, pageNumber, count, callback)
</h3>
<p>Retrieve a list of conference participants</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>muted</th><td>Nullable&lt;bool&gt;</td><td>Set to null to retrieve all, true to retrieve muted, false to retrieve unmuted</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>Which page number to start retrieving from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many participants to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;ParticipantResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListConferenceParticipants (conferenceSid, muted, callback)
</h3>
<p>Retrieve a list of conference participants</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>muted</th><td>Nullable&lt;bool&gt;</td><td>Set to null to retrieve all, true to retrieve muted, false to retrieve unmuted</td></tr>
<tr><th>callback</th><td>Action&lt;ParticipantResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">ParticipantResult</em> 
ListConferenceParticipants (conferenceSid, muted, pageNumber, count)
</h3>
<p>Retrieve a list of conference participants. Makes a GET request to a Conference Participants List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>muted</th><td>Nullable&lt;bool&gt;</td><td>Set to null to retrieve all, true to retrieve muted, false to retrieve unmuted</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>Which page number to start retrieving from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many participants to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">ParticipantResult</em> 
ListConferenceParticipants (conferenceSid, muted)
</h3>
<p>Retrieve a list of conference participants. Makes a GET request to a Conference Participants List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>muted</th><td>Nullable&lt;bool&gt;</td><td>Set to null to retrieve all, true to retrieve muted, false to retrieve unmuted</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">ConferenceResult</em> 
ListConferences (options)
</h3>
<p>Returns a list of conferences within an account.<br />
The list includes paging information and is sorted by DateUpdated, with most recent conferences first.<br />
Makes a POST request to the Conferences List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>ConferenceListRequest</td><td>List filter options. Only properties with values are included in request.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">ConferenceResult</em> 
ListConferences ()
</h3>
<p>Returns a list of conferences within an account.<br />
The list includes paging information and is sorted by DateUpdated, with most recent conferences first.<br />
Makes a GET request to the Conferences List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListConferences (options, callback)
</h3>
<p>Returns a list of conferences within an account. The list includes paging information and is sorted by DateUpdated, with most recent conferences first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>options</th><td>ConferenceListRequest</td><td>List filter options. Only properties with values are included in request.</td></tr>
<tr><th>callback</th><td>Action&lt;ConferenceResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListConferences (callback)
</h3>
<p>Returns a list of conferences within an account. The list includes paging information and is sorted by DateUpdated, with most recent conferences first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;ConferenceResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListIncomingPhoneNumbers (callback)
</h3>
<p>List all incoming phone numbers on current account. Makes a GET request to the IncomingPhoneNumber List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;IncomingPhoneNumberResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">IncomingPhoneNumberResult</em> 
ListIncomingPhoneNumbers (phoneNumber, friendlyName, pageNumber, count)
</h3>
<p>List incoming phone numbers on current account with filters</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>phoneNumber</th><td>string</td><td>Optional phone number to match</td></tr>
<tr><th>friendlyName</th><td>string</td><td>Optional friendly name to match</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>Page number to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many results to return</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListIncomingPhoneNumbers (phoneNumber, friendlyName, pageNumber, count, callback)
</h3>
<p>List incoming phone numbers on current account with filters. Makes a GET request to the IncomingPhoneNumber List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>phoneNumber</th><td>string</td><td>Optional phone number to match</td></tr>
<tr><th>friendlyName</th><td>string</td><td>Optional friendly name to match</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>Page number to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many results to return</td></tr>
<tr><th>callback</th><td>Action&lt;IncomingPhoneNumberResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">IncomingPhoneNumberResult</em> 
ListIncomingPhoneNumbers ()
</h3>
<p>List all incoming phone numbers on current account</p>
<hr />
<h3>
<em style="font-weight:normal;">NotificationResult</em> 
ListNotifications (log, messageDate, pageNumber, count)
</h3>
<p>Returns a filtered list of notifications generated for an account.<br />
The list includes paging information and is sorted by DateUpdated, with most recent notifications first.<br />
Makes a GET request to a Notifications List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>log</th><td>Nullable&lt;int&gt;</td><td>Only show notifications for this log, using the integer log values: 0 is ERROR, 1 is WARNING</td></tr>
<tr><th>messageDate</th><td>Nullable&lt;DateTime&gt;</td><td>Only show notifications for this date (in GMT)</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page number to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many notifications to return</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">NotificationResult</em> 
ListNotifications ()
</h3>
<p>Returns a list of notifications generated for an account.<br />
The list includes paging information and is sorted by DateUpdated, with most recent notifications first.<br />
Makes a GET request to a Notifications List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListNotifications (callback)
</h3>
<p>Returns a list of notifications generated for an account. The list includes paging information and is sorted by DateUpdated, with most recent notifications first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;NotificationResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListNotifications (log, messageDate, pageNumber, count, callback)
</h3>
<p>Returns a filtered list of notifications generated for an account. The list includes paging information and is sorted by DateUpdated, with most recent notifications first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>log</th><td>Nullable&lt;int&gt;</td><td>Only show notifications for this log, using the integer log values: 0 is ERROR, 1 is WARNING</td></tr>
<tr><th>messageDate</th><td>Nullable&lt;DateTime&gt;</td><td>Only show notifications for this date (in GMT)</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page number to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many notifications to return</td></tr>
<tr><th>callback</th><td>Action&lt;NotificationResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListOutgoingCallerIds (phoneNumber, friendlyName, pageNumber, count, callback)
</h3>
<p>Returns a filtered list of validated outgoing caller IDs. The list includes paging information.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>phoneNumber</th><td>string</td><td>If present, filter the list by the value provided</td></tr>
<tr><th>friendlyName</th><td>string</td><td>If present, filter the list by the value provided</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>If present, start the results from the specified page</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>If present, return the specified number of results, up to 1000</td></tr>
<tr><th>callback</th><td>Action&lt;OutgoingCallerIdResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListOutgoingCallerIds (callback)
</h3>
<p>Returns a list of validated outgoing caller IDs. The list includes paging information.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;OutgoingCallerIdResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">OutgoingCallerIdResult</em> 
ListOutgoingCallerIds ()
</h3>
<p>Returns a list of validated outgoing caller IDs. The list includes paging information.<br />
Makes a GET request to an OutgoingCallerIds List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">OutgoingCallerIdResult</em> 
ListOutgoingCallerIds (phoneNumber, friendlyName, pageNumber, count)
</h3>
<p>Returns a filtered list of validated outgoing caller IDs. The list includes paging information.<br />
Makes a GET request to an OutgoingCallerIds List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>phoneNumber</th><td>string</td><td>If present, filter the list by the value provided</td></tr>
<tr><th>friendlyName</th><td>string</td><td>If present, filter the list by the value provided</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>If present, start the results from the specified page</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>If present, return the specified number of results, up to 1000</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListRecordings (callback)
</h3>
<p>Returns a list of Recordings, each representing a recording generated during the course of a phone call. The list includes paging information.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;RecordingResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">RecordingResult</em> 
ListRecordings ()
</h3>
<p>Returns a list of Recordings, each representing a recording generated during the course of a phone call.<br />
The list includes paging information.<br />
Makes a GET request to the Recordings List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">RecordingResult</em> 
ListRecordings (callSid, dateCreated, pageNumber, count)
</h3>
<p>Returns a filtered list of Recordings, each representing a recording generated during the course of a phone call.<br />
The list includes paging information.<br />
Makes a GET request to the Recordings List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>(Optional) The CallSid to retrieve recordings for</td></tr>
<tr><th>dateCreated</th><td>Nullable&lt;DateTime&gt;</td><td>(Optional) The date the recording was created (GMT)</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many results to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListRecordings (callSid, dateCreated, pageNumber, count, callback)
</h3>
<p>Returns a filtered list of Recordings, each representing a recording generated during the course of a phone call. The list includes paging information.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>(Optional) The CallSid to retrieve recordings for</td></tr>
<tr><th>dateCreated</th><td>Nullable&lt;DateTime&gt;</td><td>(Optional) The date the recording was created (GMT)</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>How many results to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;RecordingResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListShortCodes (shortCode, friendlyName, callback)
</h3>
<p>Returns a list of ShortCode resource representations, each representing a short code within your account.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>shortCode</th><td>string</td><td>Only show the ShortCode resources that match this pattern. You can specify partial numbers and use '*' as a wildcard for any digit.</td></tr>
<tr><th>friendlyName</th><td>string</td><td>Only show the ShortCode resources with friendly names that exactly match this name.</td></tr>
<tr><th>callback</th><td>Action&lt;SmsShortCodeResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsShortCodeResult</em> 
ListShortCodes (shortCode, friendlyName)
</h3>
<p>Returns a list of ShortCode resource representations, each representing a short code within your account.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>shortCode</th><td>string</td><td>Only show the ShortCode resources that match this pattern. You can specify partial numbers and use '*' as a wildcard for any digit.</td></tr>
<tr><th>friendlyName</th><td>string</td><td>Only show the ShortCode resources with friendly names that exactly match this name.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListSmsMessages (callback)
</h3>
<p>Returns a list of SMS messages. The list includes paging information and is sorted by DateSent, with most recent messages first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;SmsMessageResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListSmsMessages (to, from, dateSent, pageNumber, count, callback)
</h3>
<p>Returns a filtered list of SMS messages. The list includes paging information and is sorted by DateSent, with most recent messages first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>to</th><td>string</td><td>(Optional) The phone number of the message recipient</td></tr>
<tr><th>from</th><td>string</td><td>(Optional) The phone number of the message sender</td></tr>
<tr><th>dateSent</th><td>Nullable&lt;DateTime&gt;</td><td>(Optional) The date the message was sent (GMT)</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>(Optional) The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>(Optional) The number of results to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;SmsMessageResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListSubAccounts (callback)
</h3>
<p>List all subaccounts created for the authenticated account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;AccountResult&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">AccountResult</em> 
ListSubAccounts ()
</h3>
<p>List all subaccounts created for the authenticated account. Makes a GET request to the Account List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListTranscriptions (recordingSid, pageNumber, count, callback)
</h3>
<p>Returns a set of Transcriptions for a specific recording that includes paging information, sorted by 'DateUpdated', with most recent transcripts first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to retrieve transcriptions for</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>The number of results to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;TranscriptionResult&gt;</td><td>Method to call upon completion of request</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">TranscriptionResult</em> 
ListTranscriptions (pageNumber, count)
</h3>
<p>Returns a paged set of Transcriptions that includes paging information, sorted by 'DateUpdated', with most recent transcripts first.<br />
Makes a GET request to the Transcriptions List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>The number of results to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">TranscriptionResult</em> 
ListTranscriptions ()
</h3>
<p>Returns a set of Transcriptions that includes paging information, sorted by 'DateUpdated', with most recent transcripts first.<br />
Makes a GET request to the Transcriptions List resource.</p>
<hr />
<h3>
<em style="font-weight:normal;">TranscriptionResult</em> 
ListTranscriptions (recordingSid, pageNumber, count)
</h3>
<p>Returns a set of Transcriptions for a specific recording that includes paging information, sorted by 'DateUpdated',<br />
with most recent transcripts first. Makes a GET request to a Recording Transcriptions List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>recordingSid</th><td>string</td><td>The Sid of the recording to retrieve transcriptions for</td></tr>
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>The number of results to retrieve</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListTranscriptions (pageNumber, count, callback)
</h3>
<p>Returns a paged set of Transcriptions that includes paging information, sorted by 'DateUpdated', with most recent transcripts first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>pageNumber</th><td>Nullable&lt;int&gt;</td><td>The page to start retrieving results from</td></tr>
<tr><th>count</th><td>Nullable&lt;int&gt;</td><td>The number of results to retrieve</td></tr>
<tr><th>callback</th><td>Action&lt;TranscriptionResult&gt;</td><td>The method to call upon the completion of the request</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
ListTranscriptions (callback)
</h3>
<p>Returns a set of Transcriptions that includes paging information, sorted by 'DateUpdated', with most recent transcripts first.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callback</th><td>Action&lt;TranscriptionResult&gt;</td><td>The method to call upon the completion of the request</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
MuteConferenceParticipant (conferenceSid, callSid, callback)
</h3>
<p>Change a participant of a conference to be muted</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call to mute</td></tr>
<tr><th>callback</th><td>Action&lt;Participant&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Participant</em> 
MuteConferenceParticipant (conferenceSid, callSid)
</h3>
<p>Change a participant of a conference to be muted. Makes a GET request to a Conference Participant Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call to mute</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Call</em> 
RedirectCall (callSid, redirectUrl, redirectMethod)
</h3>
<p>Redirect a call in progress to a new TwiML URL.  Makes a POST request to a Call Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>The Sid of the call to redirect</td></tr>
<tr><th>redirectUrl</th><td>string</td><td>The URL to redirect the call to.</td></tr>
<tr><th>redirectMethod</th><td>string</td><td>The HTTP method to use when requesting the redirectUrl</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
RedirectCall (callSid, redirectUrl, redirectMethod, callback)
</h3>
<p>Redirect a call in progress to a new TwiML URL</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>callSid</th><td>string</td><td>The Sid of the call to redirect</td></tr>
<tr><th>redirectUrl</th><td>string</td><td>The URL to redirect the call to.</td></tr>
<tr><th>redirectMethod</th><td>string</td><td>The HTTP method to use when requesting the redirectUrl</td></tr>
<tr><th>callback</th><td>Action&lt;Call&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
SendSmsMessage (from, to, body, statusCallback, callback)
</h3>
<p>Send a new SMS message to the specified recipients</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to send the message from. Must be a Twilio-provided or ported local (not toll-free) number. Validated outgoing caller IDs cannot be used.</td></tr>
<tr><th>to</th><td>string</td><td>The phone number to send the message to. If using the Sandbox, this number must be a validated outgoing caller ID</td></tr>
<tr><th>body</th><td>string</td><td>The message to send. Must be 160 characters or less.</td></tr>
<tr><th>statusCallback</th><td>string</td><td>A URL that Twilio will POST to when your message is processed. Twilio will POST the SmsSid as well as SmsStatus=sent or SmsStatus=failed</td></tr>
<tr><th>callback</th><td>Action&lt;SmsMessage&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsMessage</em> 
SendSmsMessage (from, to, body)
</h3>
<p>Send a new SMS message to the specified recipients.<br />
Makes a POST request to the SMSMessages List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to send the message from. Must be a Twilio-provided or ported local (not toll-free) number. Validated outgoing caller IDs cannot be used.</td></tr>
<tr><th>to</th><td>string</td><td>The phone number to send the message to. If using the Sandbox, this number must be a validated outgoing caller ID</td></tr>
<tr><th>body</th><td>string</td><td>The message to send. Must be 160 characters or less.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
SendSmsMessage (from, to, body, callback)
</h3>
<p>Send a new SMS message to the specified recipients</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to send the message from. Must be a Twilio-provided or ported local (not toll-free) number. Validated outgoing caller IDs cannot be used.</td></tr>
<tr><th>to</th><td>string</td><td>The phone number to send the message to. If using the Sandbox, this number must be a validated outgoing caller ID</td></tr>
<tr><th>body</th><td>string</td><td>The message to send. Must be 160 characters or less.</td></tr>
<tr><th>callback</th><td>Action&lt;SmsMessage&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsMessage</em> 
SendSmsMessage (from, to, body, statusCallback)
</h3>
<p>Send a new SMS message to the specified recipients<br />
Makes a POST request to the SMSMessages List resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>from</th><td>string</td><td>The phone number to send the message from. Must be a Twilio-provided or ported local (not toll-free) number. Validated outgoing caller IDs cannot be used.</td></tr>
<tr><th>to</th><td>string</td><td>The phone number to send the message to. If using the Sandbox, this number must be a validated outgoing caller ID</td></tr>
<tr><th>body</th><td>string</td><td>The message to send. Must be 160 characters or less.</td></tr>
<tr><th>statusCallback</th><td>string</td><td>A URL that Twilio will POST to when your message is processed. Twilio will POST the SmsSid as well as SmsStatus=sent or SmsStatus=failed</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UnmuteConferenceParticipant (conferenceSid, callSid, callback)
</h3>
<p>Change a participant of a conference to be unmuted</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call to unmute</td></tr>
<tr><th>callback</th><td>Action&lt;Participant&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Participant</em> 
UnmuteConferenceParticipant (conferenceSid, callSid)
</h3>
<p>Change a participant of a conference to be unmuted. Makes a GET request to a Conference Participant Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>conferenceSid</th><td>string</td><td>The Sid of the conference</td></tr>
<tr><th>callSid</th><td>string</td><td>The Sid of the call to unmute</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Account</em> 
UpdateAccountName (friendlyName)
</h3>
<p>Update the friendly name associated with the currently authenticated account. Makes a POST request to an Account Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>Name to use when updating</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UpdateAccountName (friendlyName, callback)
</h3>
<p>Update the friendly name associated with the currently authenticated account</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>friendlyName</th><td>string</td><td>Name to use when updating</td></tr>
<tr><th>callback</th><td>Action&lt;Account&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Application</em> 
UpdateApplication (applicationSid, friendlyName, options)
</h3>
<p>Tries to update the application's properties, and returns the updated resource representation if successful.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>applicationSid</th><td>string</td><td>The Sid of the application to update</td></tr>
<tr><th>friendlyName</th><td>string</td><td>The friendly name to rename the application to (optional, null to leave as-is)</td></tr>
<tr><th>options</th><td>ApplicationOptions</td><td>Which settings to update. Only properties with values set will be updated.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UpdateApplication (applicationSid, friendlyName, options, callback)
</h3>
<p>Tries to update the application's properties, and returns the updated resource representation if successful.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>applicationSid</th><td>string</td><td>The Sid of the application to update</td></tr>
<tr><th>friendlyName</th><td>string</td><td>The friendly name to rename the application to (optional, null to leave as-is)</td></tr>
<tr><th>options</th><td>ApplicationOptions</td><td>Which settings to update. Only properties with values set will be updated.</td></tr>
<tr><th>callback</th><td>Action&lt;Application&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UpdateIncomingPhoneNumber (incomingPhoneNumberSid, options, callback)
</h3>
<p>Update the settings of an incoming phone number. Makes a POST request to an IncomingPhoneNumber Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>incomingPhoneNumberSid</th><td>string</td><td>The Sid of the phone number to update</td></tr>
<tr><th>options</th><td>PhoneNumberOptions</td><td>Which settings to update. Only properties with values set will be updated.</td></tr>
<tr><th>callback</th><td>Action&lt;IncomingPhoneNumber&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">IncomingPhoneNumber</em> 
UpdateIncomingPhoneNumber (incomingPhoneNumberSid, options)
</h3>
<p>Update the settings of an incoming phone number</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>incomingPhoneNumberSid</th><td>string</td><td>The Sid of the phone number to update</td></tr>
<tr><th>options</th><td>PhoneNumberOptions</td><td>Which settings to update. Only properties with values set will be updated.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">OutgoingCallerId</em> 
UpdateOutgoingCallerIdName (outgoingCallerIdSid, friendlyName)
</h3>
<p>Update the FriendlyName associated with a validated outgoing caller ID entry.<br />
Makes a POST request to an OutgoingCallerId Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>outgoingCallerIdSid</th><td>string</td><td>The Sid of the outgoing caller ID entry</td></tr>
<tr><th>friendlyName</th><td>string</td><td>The name to update the FriendlyName to</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UpdateOutgoingCallerIdName (outgoingCallerIdSid, friendlyName, callback)
</h3>
<p>Update the FriendlyName associated with a validated outgoing caller ID entry</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>outgoingCallerIdSid</th><td>string</td><td>The Sid of the outgoing caller ID entry</td></tr>
<tr><th>friendlyName</th><td>string</td><td>The name to update the FriendlyName to</td></tr>
<tr><th>callback</th><td>Action&lt;OutgoingCallerId&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">Sandbox</em> 
UpdateSandbox (voiceUrl, voiceMethod, smsUrl, smsMethod)
</h3>
<p>Update the TwiML voice and SMS URLs associated with the sandbox number.<br />
Makes a POST request to the Sandbox Instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>voiceUrl</th><td>string</td><td>The URL to use for incoming calls to your sandbox number.</td></tr>
<tr><th>voiceMethod</th><td>string</td><td>The HTTP method to use for incoming calls to your sandbox number.</td></tr>
<tr><th>smsUrl</th><td>string</td><td>The URL to use for incoming SMS text messages sent to your sandbox number.</td></tr>
<tr><th>smsMethod</th><td>string</td><td>The HTTP method to use for incoming text messages sent to your sandbox number.</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UpdateSandbox (voiceUrl, voiceMethod, smsUrl, smsMethod, callback)
</h3>
<p>Update the TwiML voice and SMS URLs associated with the sandbox number</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>voiceUrl</th><td>string</td><td>The URL to use for incoming calls to your sandbox number.</td></tr>
<tr><th>voiceMethod</th><td>string</td><td>The HTTP method to use for incoming calls to your sandbox number.</td></tr>
<tr><th>smsUrl</th><td>string</td><td>The URL to use for incoming SMS text messages sent to your sandbox number.</td></tr>
<tr><th>smsMethod</th><td>string</td><td>The HTTP method to use for incoming text messages sent to your sandbox number.</td></tr>
<tr><th>callback</th><td>Action&lt;Sandbox&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">void</em> 
UpdateShortCode (shortCodeSid, friendlyName, apiVersion, smsUrl, smsMethod, smsFallbackUrl, smsFallbackMethod, callback)
</h3>
<p>Tries to update the shortcode's properties, and returns the updated resource representation if successful.<br />
Makes a POST request to the ShortCode instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>shortCodeSid</th><td>string</td><td>The Sid of the ShortCode instance to update</td></tr>
<tr><th>friendlyName</th><td>string</td><td>A human readable description of the short code, with maximum length 64 characters.</td></tr>
<tr><th>apiVersion</th><td>string</td><td>SMSs to this short code will start a new TwiML session with this API version.</td></tr>
<tr><th>smsUrl</th><td>string</td><td>The URL that Twilio should request when somebody sends an SMS to the short code.</td></tr>
<tr><th>smsMethod</th><td>string</td><td>The HTTP method that should be used to request the SmsUrl. Either GET or POST.</td></tr>
<tr><th>smsFallbackUrl</th><td>string</td><td>A URL that Twilio will request if an error occurs requesting or executing the TwiML at the SmsUrl.</td></tr>
<tr><th>smsFallbackMethod</th><td>string</td><td>The HTTP method that should be used to request the SmsFallbackUrl. Either GET or POST.</td></tr>
<tr><th>callback</th><td>Action&lt;SmsShortCode&gt;</td><td>Method to call upon successful completion</td></tr>
</table>
<hr />
<h3>
<em style="font-weight:normal;">SmsShortCode</em> 
UpdateShortCode (shortCodeSid, friendlyName, apiVersion, smsUrl, smsMethod, smsFallbackUrl, smsFallbackMethod)
</h3>
<p>Tries to update the shortcode's properties, and returns the updated resource representation if successful.<br />
Makes a POST request to the ShortCode instance resource.</p>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
						
<tr><th>shortCodeSid</th><td>string</td><td>The Sid of the ShortCode instance to update</td></tr>
<tr><th>friendlyName</th><td>string</td><td>A human readable description of the short code, with maximum length 64 characters.</td></tr>
<tr><th>apiVersion</th><td>string</td><td>SMSs to this short code will start a new TwiML session with this API version.</td></tr>
<tr><th>smsUrl</th><td>string</td><td>The URL that Twilio should request when somebody sends an SMS to the short code.</td></tr>
<tr><th>smsMethod</th><td>string</td><td>The HTTP method that should be used to request the SmsUrl. Either GET or POST.</td></tr>
<tr><th>smsFallbackUrl</th><td>string</td><td>A URL that Twilio will request if an error occurs requesting or executing the TwiML at the SmsUrl.</td></tr>
<tr><th>smsFallbackMethod</th><td>string</td><td>The HTTP method that should be used to request the SmsFallbackUrl. Either GET or POST.</td></tr>
</table>
<hr />
<h2>Properties</h2>
<table>
<tr><th>Name</th><th>Type</th><th>Summary</th></tr>
<tr><th>ApiVersion</th><td>string</td><td>Twilio API version to use when making requests</td></tr>
<tr><th>BaseUrl</th><td>string</td><td>Base URL of API (defaults to https://api.twilio.com)</td></tr>
</table>
