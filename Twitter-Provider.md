## Developer account

### Create application

* Go to [`Twitter`](https://apps.twitter.com)
* Create application by tap on `Create New App` button.
* Fill all fields that are requirement.
* Fill **`Callback URL`** field. It is one of parameters that are needed for using by `TwitterProvider`. 
* Agree with `Developer Agreement` by check of a box.
* Press `Create your Twitter application` button to finish create an application.

![](https://github.com/rubygarage/authorize-me/blob/master/Images/Twitter-Settings.png)

There are two parameters on `Keys and Access Tokens` tab that also needed for using by `TwitterProvider`: 
* **`Consumer Key (API Key)`**
* **`Consumer Secret (API Secret)`**

![](https://github.com/rubygarage/authorize-me/blob/master/Images/Twitter-KeysAndAccessTokens.png)

## Xcode project

### Step 1: Create and configure plist file

Create `Twitter.plist` file and add into it following code:

```xml
<key>consumerKey</key>
<string>Consumer Key (API Key)</string>
<key>consumerSecret</key>
<string>Consumer Secret (API Secret)</string>
<key>redirectUri</key>
<string>Callback URL</string>
```

### Step 2: Use framework

Use `Authorize` manager that authorize user with `TwitterSystemProvider` if it possible, but in other case manager authorize user with `TwitterWebProvider`.

````swift
Authorize.me.on("Twitter") { session, error in
    guard let session = session else {
        print("Problem with \(error!)")
        return
    }
    
    print("Authorized with Twitter")
    print("Token: \(session.token)")
    print("Username: \(session.user.name)")
}
````

To separate usage of various providers, use `TwitterSystemProvider` and `TwitterWebProvider` apart.

````swift
class ViewController: UIViewController {
    
    @IBOutlet var usernameLabel: UILabel!
    
    var provider: Provider?
    
    @IBAction func systemButtonPressed(_ sender: Any) {
        provider = TwitterSystemProvider()
        authorizeMe()
    }
    
    @IBAction func webButtonPressed(_ sender: Any) {
        provider = TwitterWebProvider()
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