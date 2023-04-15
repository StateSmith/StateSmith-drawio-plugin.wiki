Benefits to this workflow:
* vscode doesn't yet support multiple monitors. You can use the offline draw.io app so that one monitor has your diagram, and the other has your other code. This would probably be the best for C# developers that want to use Visual Studio.


# Using plugin with draw.io online https://app.diagrams.net/
You can copy the contents of `StateSmith-drawio-plugin-<version>.js` and paste directly into your browsers developer console to load the plugin.

![use-online](https://user-images.githubusercontent.com/274012/213779641-c44d43ec-3490-4b53-ad29-08bf86f2c28b.gif)

If you rely on this, you can also use a [Chrome snippet](https://developer.chrome.com/docs/devtools/javascript/snippets/) to make it fast and easy to do the custom javascript injection (no copy and paste).

If there's enough interest, we can also create a [tampermonkey script](https://www.tampermonkey.net/) so that the injection is automatic.

# Using plugin with draw.io offline application
Open the developer tools as shown below and follow the above steps.

![image](https://user-images.githubusercontent.com/274012/213777867-0f7f42fa-aa71-42d6-bbe7-84f141320eab.png)

It would be nice if we could integrate more officially with the application. Want to help? See issue: https://github.com/StateSmith/StateSmith-drawio-plugin/issues/5
