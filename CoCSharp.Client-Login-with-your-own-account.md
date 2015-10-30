### If you want to use the CoCSharp.Client with you own CoC account, please follow these introductions:

**Requirements:**

* **rooted Bluestacks with the app "Hosts Editor" installed**
* **or rooted phone with the app "Hosts Editor" installed**

Firtst of all, open the `CoCSharp` library in you Visual Studio and set the `CoCSharp.Proxy` project as your starting project. Then run the project. A console application will open with the following text: `CoC# is running on *:9339`

Now open the Hosts Editor app and click on "Add Host".
Insert as IP address your local IP address from where your proxy is running. e.g: `192.168.0.2`
As Hostname you type: `gamea.clashofclans.com`

That's all! Now open the game and you will see how your proxy is logging some fancy stuff.


To login with yout own account using `CoCSharp.Client`, open the following file: C:\..\..\CoCSharp\CoCSharp.Proxy\bin\Debug\packets.log

You need your `UserID` and `UserToken` from the first packet.

Now, set `CoCSharp.Client` as the start project and run it. When you open the bin dir from `CoCSharp.Client`, you can see that there was generated an `clientConfig.xml` file. Open it and insert there your `UserID` and your `UserToken`.

Restart `CoCSharp.Client` and you are logged in with your own Account.
