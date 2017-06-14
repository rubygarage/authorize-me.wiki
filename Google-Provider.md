## Developer account

### Step 1: Create application

* Go to [`Google`](https://console.cloud.google.com/start)
* Press `Select a project` button.
* Create application by tap on `Create project` button. 
* Fill `Project name` field and press `Create` button. 

### Step 2: Configure Credentials

* Press `Go to APIs overview` button.
* Press `Credentials` button in the menu on the left side.
* Go on `OAuth consent screen` tab.
* Fill `Product name shown to users` field and press `Save` button.

![](https://github.com/rubygarage/authorize-me/blob/develop/Images/Google-OAuthConsentScreen.png)

* Go on `Credentials` tab.
* Press `Create credentials` button and choose `OAuth client ID`.
* Choose `Web application`, rename it if needed.
* Fill **`Authorized redirect URIs`** field and press `Create` button. It is one of parameters that are needed for using by `GoogleProvider`.

![](https://github.com/rubygarage/authorize-me/blob/develop/Images/Google-OAuthClientID.png)

There are two parameters in created `OAuth client ID` that also needed for using by `GoogleProvider`: 
* **`Client ID`**
* **`Client secret`**

![](https://github.com/rubygarage/authorize-me/blob/develop/Images/Google-WebView.png)

## Xcode project

### Step 1: Create and configure plist file

Create `Google.plist` file and add into it following code:

```xml
<key>clientId</key>
<string>Client ID</string>
<key>clientSecret</key>
<string>Client secret</string>
<key>redirectUri</key>
<string>Authorized redirect URI</string>
```

### Step 2: Use framework

Use `Authorize` manager that authorize user with `GoogleWebProvider`.

````swift
Authorize.me.on("Google") { session, error in
    guard let session = session else {
        print("Problem with \(error!)")
        return
    }
    
    print("Authorized with Google")
    print("Token: \(session.token)")
    print("Username: \(session.user.name)")
}
````

Use `GoogleWebProvider` without `Authorize` manager.

````swift
class ViewController: UIViewController {
    
    @IBOutlet var usernameLabel: UILabel!
    
    var provider: Provider?
    
    @IBAction func providerButtonPressed(_ sender: Any) {
        provider = GoogleWebProvider()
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