## Developer account

### Step 1: Create application

* Go to [`Facebook`](https://developers.facebook.com)
* Create application by tap on `Add a New App` button. 
* Fill `Display Name` field and press `Create App ID` button. 

### Step 2: Create and configure test application

* Create test application by tap on `Create Test App` button. 
* Change `Test App Name` if needed and press `Create Test App` button. 
* **`App ID`** on `Basic Settings` tab is one of parameters that are needed for using by `FacebookProvider`.
* Press `Add Platrorm` button and choose `iOS`.
* Fill `Bundle ID` field by string from `Bundle Identifier` field of Xcode project's target.
* Press `Save Changes` button.

![](https://github.com/rubygarage/authorize-me/blob/master/Images/Facebook-BasicSetting.png)

Switch on `Native or desktop app?` on `Advanced Settings` tab. 

![](https://github.com/rubygarage/authorize-me/blob/master/Images/Facebook-AdvancedSetting.png)

### Step 3: Add and configure Facebook Login product

* Add new product by tap on `Add Product` button.
* Find `Facebook Login` product and press `Get Started` button.
* Fill **`Valid OAuth redirect URIs`** field on `Facebook Login Settings` tab. It is second parameter that is needed for using by `FacebookProvider`.

![](https://github.com/rubygarage/authorize-me/blob/master/Images/Facebook-LoginProductSettings.png)

## Xcode project

### Step 1: Create and configure plist file

Create `Facebook.plist` file and add into it following code:

```xml
<key>appId</key>
<string>App ID</string>
<key>redirectUri</key>
<string>Valid OAuth redirect URI</string>
```

### Step 2: Use framework

Use `Authorize` manager that authorize user with `FacebookSystemProvider` if it possible, but in other case manager authorize user with `FacebookWebProvider`.

````swift
Authorize.me.on("Facebook") { session, error in
    guard let session = session else {
        print("Problem with \(error!)")
        return
    }
    
    print("Authorized with Facebook")
    print("Token: \(session.token)")
    print("Username: \(session.user.name)")
}
````

To separate usage of various providers, use `FacebookSystemProvider` and `FacebookWebProvider` apart.

````swift
class ViewController: UIViewController {
    
    @IBOutlet var usernameLabel: UILabel!
    
    var provider: Provider?
    
    @IBAction func systemButtonPressed(_ sender: Any) {
        provider = FacebookSystemProvider()
        authorizeMe()
    }
    
    @IBAction func webButtonPressed(_ sender: Any) {
        provider = FacebookWebProvider()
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