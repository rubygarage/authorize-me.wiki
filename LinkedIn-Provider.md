## Developer account

### Step 1: Create application

* Go to [`LinkedIn `](https://www.linkedin.com/developer/apps)
* Create application by tap on `Create Application` button.
* Fill all fields that are requirement.
* Agree with `LinkedIn API Terms of Use` by check of a box.
* Press `Submit` button to finish create an application.

### Step 2: Configure application

* Change `Default Application Permissions` by check of a box if needed.
* Fill **`Authorized Redirect URLs`** field and press `Add` button. It is one of parameters that are needed for using by `LinkedInProvider`.
* Press `Update` button to finish configure an application.

There are two parameters in created `Application` that also needed for using by `LinkedInProvider`:
* **`Client ID`**
* **`Client Secret`**

![](https://github.com/rubygarage/authorize-me/blob/develop/Images/LinkedIn.png)

## Xcode project

### Step 1: Create and configure plist file

Create `LinkeIn.plist` file and add into it following code:

```xml
<key>clientId</key>
<string>Client ID</string>
<key>clientSecret</key>
<string>Client Secret</string>
<key>redirectUri</key>
<string>Authorized Redirect URL</string>
```

### Step 2: Use framework

Use `Authorize` manager that authorize user with `LinkedInWebProvider`.

````swift
Authorize.me.on("LinkedIn") { session, error in
    guard let session = session else {
        print("Problem with \(error!)")
        return
    }
    
    print("Authorized with LinkedIn")
    print("Token: \(session.token)")
    print("Username: \(session.user.name)")
}
````

Use `LinkedInWebProvider` without `Authorize` manager.

````swift
class ViewController: UIViewController {
    
    @IBOutlet var usernameLabel: UILabel!
    
    var provider: Provider?
    
    @IBAction func providerButtonPressed(_ sender: Any) {
        provider = LinkedInWebProvider()
        authorizeMe()
    }
    
    private func authorizeMe() {
        guard let provider = provider else {
            print("Problem with provider")
            return
        }
        
        provider.authorize { [unowned self] session, error in
            self.provider = nil
            
            guard let session = session else {
                print("Problem with \(error!)")
                return
            }
            
            self.usernameLabel.text = session.user.name
        }
    }
    
}
````