Statup includes multiple Notifiers to alert you when your services are offline. You can also create your own notifier and send a Push Request to this repo! Creating a custom notifier is pretty easy as long as you follow the requirements. A notifier will automatically be installed into the users Statup database.

## Notifier Requirements
- Must have a unique `METHOD` name
- Struct must have `*notifier.Notification` pointer in it. 
- Must create and add your notifier variable in `init()`
- Should have a form for user to input their variables/keys. `Form: []notifier.NotificationForm`

## Notification Interface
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

## Basic Example Notifier
Below is a full example of a Statup notifier which will give you a good example of how to create your own.
```go
package notifiers

import (
	"github.com/hunterlong/statup/types"
        "github.com/hunterlong/statup/core/notifier"
)

type Example struct {
	*notifier.Notification                         // create a new struct using *Notification
}

const (
	EXAMPLE_METHOD       = "example"      // give your notifier a unique name (no spaces)
)

var example = &Example{&notifier.Notification{
	Method: EXAMPLE_METHOD,
	Host:   "http://exmaplehost.com",
	Form: []notifier.NotificationForm{{
		Type:        "text",
		Title:       "Host",
		Placeholder: "Insert your Host here.",
		DbField:     "host",
	}, {
		Type:        "text",
		Title:       "Username",
		Placeholder: "Insert your Username here.",
		DbField:     "username",
	}, {
		Type:        "password",
		Title:       "Password",
		Placeholder: "Insert your Password here.",
		DbField:     "password",
	}, {
		Type:        "number",
		Title:       "Port",
		Placeholder: "Insert your Port here.",
		DbField:     "port",
	}, {
		Type:        "text",
		Title:       "API Key",
		Placeholder: "Insert your API Key here",
		DbField:     "api_key",
	}, {
		Type:        "text",
		Title:       "API Secret",
		Placeholder: "Insert your API Secret here",
		DbField:     "api_secret",
	}, {
		Type:        "text",
		Title:       "Var 1",
		Placeholder: "Insert your Var1 here",
		DbField:     "var1",
	}, {
		Type:        "text",
		Title:       "Var2",
		Placeholder: "Var2 goes here",
		DbField:     "var2",
	}}},
}

// AddNotifier(example) inside init() is required!
func init() {
	notifier.AddNotifier(example)
}

// Run is required for the Notifier interface
func (n *Example) Run() error {
        // this function can be a go routine if you need it
	return nil
}

// OnSave is required for the Notifier interface
func (n *Example) OnSave() error {
        // this function is triggered when the notifier's form is saved
	return nil
}

// Select is required for the Notifier interface
func (n *Example) Select() *Notification {
	return n.Notification
}

func (n *Example) OnSuccess(s *types.Service) {
       // When a service is successful this function will be triggered!
}

func (n *Example) OnFailure(s *types.Service, f *types.Failure) {
       // When a service is failing this function will be triggered!
}
```