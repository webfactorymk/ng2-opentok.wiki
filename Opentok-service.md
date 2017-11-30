Opentok service currently supports video chat only between two entities.
### **It can be used to shorten the implementation logic for the developers, BUT is not required. You can use the models directly, according to your own needs.**

This service offers the methods necessary to handle the basic flow of a video chat. Some of the methods from the Opentok.js library are combined in one method in a flow required from the documentation. This service basically adds an  abstraction layer to eliminate the extra implementations for the developers. 

Here is the documentation of the offered methods:

`isWebRTCSupported():boolean`
- [Checks if the system supports OpenTok for WebRTC.](https://tokbox.com/developer/sdks/js/reference/OT.html#checkSystemRequirements) 

`connectToSession(sessionId: string, token: string):Observable<OTSession> `
- Initializes a session for the given session id 
- Connects to the session with the specified token
- Returns the new session to which a connection was established as an observable value.

`initCaller(publisherTag?: string, publisherProperties?: {}): Observable<OTPublisher> `
- [Initializes a publisher](https://tokbox.com/developer/sdks/js/reference/OT.html#initPublisher)
- Returns observable publisher object

`call():Observable<boolean> `
- [Publishes the new publisher to the active session](https://tokbox.com/developer/sdks/js/reference/Session.html#publish)
- Returns always observable with value true

`hangUp():void`
- [Stops publishing streams to session](https://tokbox.com/developer/sdks/js/reference/Session.html#unpublish)
- [Unsubscribes local subscriber from the current session](https://tokbox.com/developer/sdks/js/reference/Session.html#unsubscribe)
- [Stops listening to all events in the current session](https://tokbox.com/developer/sdks/js/reference/OT.html#off)
- [Disconnects from the session](https://tokbox.com/developer/sdks/js/reference/Session.html#disconnect)
- [Stops listening to all publisher events](https://tokbox.com/developer/sdks/js/reference/Publisher.html#off)
- [Destroys publisher](https://tokbox.com/developer/sdks/js/reference/Publisher.html#destroy)
- [Stops listening to all subscriber events](https://tokbox.com/developer/sdks/js/reference/Subscriber.html#off)

`publishVideo(show: boolean):void`
- [Publishes or unpublished a video stream depending on the show parameter](https://tokbox.com/developer/sdks/js/reference/Publisher.html#publishVideo)

`onIncomingCall(subscriberTag?: string, subscriberProperties?: {}): Observable<OTStreamEvent>` 
- [Listens to streamCreated event and subscribes to the stream](https://tokbox.com/developer/sdks/js/reference/Session.html#subscribe)
- Returns [OTStreamEvent](https://tokbox.com/developer/sdks/js/reference/StreamEvent.html) as an observable value.

`onEndCall(): Observable<OTConnectionEvent> `
- [Listens to connectionDestroyed events](https://tokbox.com/developer/sdks/js/reference/ConnectionEvent.html)
- Returns [OTConnectionEvent](https://tokbox.com/developer/sdks/js/reference/ConnectionEvent.html) as an observable value.

`onNetworkFailedForPublisher(): Observable<OTSessionDisconnectEvent> `
- Listens to [sessionDisconnected events](https://tokbox.com/developer/sdks/js/reference/SessionDisconnectEvent.html) and filters them by the reason **networkDissconnected**
- Returns [OTSessionDisconnectEvent](https://tokbox.com/developer/sdks/js/reference/SessionDisconnectEvent.html) as an observable value.
   
`getSubscriberScreenshot():string`
- [Returns the base-64-encoded string of PNG data representing the Subscriber video](https://tokbox.com/developer/sdks/js/reference/Subscriber.html#getImgData) 

`onVideoChanged(): Observable<OTStreamPropertyChangedEvent> `
- Listens to streamPropertyChanged event and filters only the video value changes
- Returns [OTStreamPropertyChangedEvent](https://tokbox.com/developer/sdks/js/reference/StreamPropertyChangedEvent.html) as an observable value.

`sendSignal(signalType?: string, data?: string): Observable<boolean>` 
- [Sends signal to everybody in the session](https://tokbox.com/developer/sdks/js/reference/Session.html#signal)
- Returns always observable with value true

`onSignal(signalType?: string):Observable<OTSignalEvent>`
- [Listens to signals in the current session](https://tokbox.com/developer/guides/signaling/js/#receive_signals)
- Returns an [OTSignalEvent](https://tokbox.com/developer/sdks/js/reference/SignalEvent.html)

`onReconnecting(): Observable<OTEvent>`
- [Listens to sessionReconnecting event](https://tokbox.com/developer/sdks/js/reference/Session.html#event:sessionReconnecting)
- Returns a basic [event](https://tokbox.com/developer/sdks/js/reference/Event.html)

`onReconnected(): Observable<OTEvent>` 
- [Listens to sessionReconnected event](https://tokbox.com/developer/sdks/js/reference/Session.html#event:sessionReconnected)
- Returns a basic [event](https://tokbox.com/developer/sdks/js/reference/Event.html)

`onOpenMediaAccessDialog(): Observable<OTEvent>` 
- Listens to [accessDialogOpened event](https://tokbox.com/developer/sdks/js/reference/Publisher.html#events), dispatched when the user has clicked the Allow button, granting the app access to the camera and microphone.
- Returns a basic [event](https://tokbox.com/developer/sdks/js/reference/Event.html)

`onClosedMediaAccessDialog(): Observable<OTEvent>`
- Listens to [accessDialogClosed event](https://tokbox.com/developer/sdks/js/reference/Publisher.html#events), dispatched when the Allow/Deny box is closed. (This is the dialog box in which the user can grant the app access to the camera and microphone.)

`onMediaAccessDenied(): Observable<OTEvent>` 
- Listens to [accessDenied event](https://tokbox.com/developer/sdks/js/reference/Publisher.html#events), dispatched when the user has clicked the Deny button, preventing the app from having access to the camera and microphone.
- Returns a basic [event](https://tokbox.com/developer/sdks/js/reference/Event.html)

`onMediaAccessAllowed(): Observable<OTEvent>`
- Listens to [accessAllowed event](https://tokbox.com/developer/sdks/js/reference/Publisher.html#events), dispatched when the user has clicked the Allow button, granting the app access to the camera and microphone. The Publisher object has an accessAllowed property which indicates whether the user has granted access to the camera and microphone.
- Returns a basic [event](https://tokbox.com/developer/sdks/js/reference/Event.html)

`onAudioLevelUpdated(): Observable<OTAudioLevelUpdatedEvent>` 
- Listens to [audioLevelUpdated event](https://tokbox.com/developer/sdks/js/reference/Publisher.html#events),
dispatched periodically to indicate the publisher's audio level. The event is dispatched up to 60 times per second, depending on the browser. The audioLevel property of the event is audio level, from 0 to 1.0. See AudioLevelUpdatedEvent for more information.