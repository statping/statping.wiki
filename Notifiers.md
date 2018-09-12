Statup includes multiple Notifiers to alert you when your services are offline. You can also create your own notifier and send a Push Request to this repo! Creating a custom notifier is pretty easy as long as you follow the requirements. A notifier will automatically be installed into the users Statup database.

## Notifier Requirements
- Must have a unique `METHOD` name
- Struct must have `*notifier.Notification` pointer in it. 
- Must create and add your notifier variable in `init()`
- Should have a form for user to input their variables/keys. `Form: []notifier.NotificationForm`

## Notifier Interface
Statup has the `Notifier` interface which you'll need to include in your notifier. Below is the current interface.
```go
// Notifier interface is required to create a new Notifier
type Notifier interface {
	// Run will trigger inside of the notifier when enabled
	Run() error
	// OnSave is triggered when the notifier is saved
	OnSave() error
	// Test will run a function inside the notifier to Test if it works
	Test() error
	// Select returns the *Notification for a notifier
	Select() *Notification
}
```

Include `OnSuccess` and `OnFailure` to receive triggers when a service is online or offline.
```go
// BasicEvents includes the most minimal events, failing and successful service triggers
type BasicEvents interface {
	// OnSuccess is triggered when a service is successful
	OnSuccess(*types.Service)
	// OnFailure is triggered when a service is failing
	OnFailure(*types.Service, *types.Failure)
}
```

## Notifier Form
Include a form with your notifier so other users can save API keys, username, passwords, and other values. 

#### Accepted DbField Values
- `host` used for a URL or API endpoint
- `host` used for a URL or API endpoint
- `host` used for a URL or API endpoint
- `host` used for a URL or API endpoint
- `host` used for a URL or API endpoint
- `host` used for a URL or API endpoint