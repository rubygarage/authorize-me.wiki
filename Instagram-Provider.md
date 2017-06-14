## Developer account

### Create application

* Go to [`Instagram`](https://www.instagram.com/developer/clients/manage/)
* Create application by tap on `Register a New Client` button.
* Fill all fields that are requirement.
* Fill **`Callback URL`** field. It is one of parameters that are needed for using by `InstagramProvider`.
* Uncheck `Disable implicit OAuth` on `Security` tab.
* Enter captcha and press `Register` button.

![](https://github.com/rubygarage/authorize-me/blob/develop/Images/Instagram-Registration.png)

There is **`Client ID`** in created `Client` that also needed for using by `InstagramProvider`.

![](https://github.com/rubygarage/authorize-me/blob/develop/Images/Instagram-Client.png)

## Xcode project

### Step 1: Create and configure plist file

Create `Instagram.plist` file and add into it following code:

```xml
<key>clientId</key>
<string>Client ID</string>
<key>redirectUri</key>
<string>Valid redirect URI</string>
```

### Step 2: Use framework

Use `Authorize` manager that authorize user with `InstagramWebProvider`.

````swift
Authorize.me.on("Instagram") { session, error in
    guard let session = session else {
        print("Problem with \(error!)")
        return
    }
    
    print("Authorized with Instagram")
    print("Token: \(session.token)")
    print("Username: \(session.user.name)")
}
````

Use `InstagramWebProvider` without `Authorize` manager.

````swift
class ViewController: UIViewController {
    
    @IBOutlet var usernameLabel: UILabel!
    
    var provider: Provider?
    
    @IBAction func providerButtonPressed(_ sender: Any) {
        provider = InstagramWebProvider()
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