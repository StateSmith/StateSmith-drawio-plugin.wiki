Benefits of this workflow:
* Supports multiple monitors. vscode doesn't yet support multiple monitors. You can use the offline draw.io app so that one monitor has your diagram, and the other has your other code. This would probably be the best for C# developers that want to use Visual Studio.
* More stable than vscode draw.io extension. Receives bug fixes much faster.
* Easily double click a `.drawio` file to launch the draw.io app.


# Using plugin with draw.io offline application
1. If you haven't already installed the draw.io offline app, download it from [draw.io github releases](https://github.com/jgraph/drawio-desktop/releases/).
2. Download [StateSmith-drawio.plugin js file](https://github.com/StateSmith/StateSmith-drawio-plugin/wiki/Downloading-a-release).
3. Add [plugin to draw.io](https://youtu.be/04EShKOB96c?si=riFi3U9YcWOBYARH&t=112).


[This video](https://www.youtube.com/watch?v=04EShKOB96c&ab_channel=StateSmith) shows you how to easily setup the draw.io offline application to use the StateSmith plugin.




[![image](https://user-images.githubusercontent.com/274012/233795981-473f5f18-a928-4325-9abe-e0dbac76d97e.png)](https://www.youtube.com/watch?v=04EShKOB96c&ab_channel=StateSmith)


# Using plugin with draw.io website
You can copy the contents of `StateSmith-drawio-plugin-<version>.js` and paste directly into your browsers developer console to load the plugin.

![use-online](https://user-images.githubusercontent.com/274012/213779641-c44d43ec-3490-4b53-ad29-08bf86f2c28b.gif)

You can also save a snippet as shown in [this video](https://www.youtube.com/watch?v=04EShKOB96c&ab_channel=StateSmith) to make it more convenient.


# draw.io for confluence can't load plugins
Limitation of draw.io. I don't think there's much we can do there. Just download the diagram from confluence and edit offline if you want to use the StateSmith plugin.