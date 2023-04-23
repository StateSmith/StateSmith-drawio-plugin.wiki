This workflow is really great for users that want to do everything from a single window. One IDE to rule them all?

# Major Known Issues
We occasionally hit either draw.io bugs or vscode draw.io bugs. Check the [issues](https://github.com/StateSmith/StateSmith-drawio-plugin/issues) page.

> Plugin won't load under WSL. See [issue 18](https://github.com/StateSmith/StateSmith-drawio-plugin/issues/18).

If you run into problems, consider using the [draw.io offline app instead](https://github.com/StateSmith/StateSmith-drawio-plugin/wiki/Use-with-app-or-website).

# Install vscode draw.io extension
Install the very popular [vscode draw.io extension](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio).

[![image](https://user-images.githubusercontent.com/274012/233817474-629e16f2-604a-48e8-9ed6-b038b3f471c3.png)
](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio)

# Setup vscode project to use StateSmith-drawio-plugin
Download the StateSmith plugin .js file (like `StateSmith-drawio-plugin-v0.6.0.js`) you want to use from the [releases page](https://github.com/StateSmith/StateSmith-drawio-plugin/releases). Look [under Assets](https://github.com/StateSmith/StateSmith-drawio-plugin/wiki/Downloading-a-release).


Move the .js file to your vscode project dir (or somewhere else if you adjust the below path to match).

Enable the StateSmith plugin by editing [.vscode/settings.json:](https://github.com/StateSmith/StateSmith/blob/63090d992be5be33abf1086d57664be0999421fd/examples/Tutorial1-complete/.vscode/settings.json)
```json
{
    "hediet.vscode-drawio.plugins": [
        {"file": "${workspaceFolder}/StateSmith-drawio-plugin-v0.1.0.js"}
    ]
}
```

When you open a draw.io file now, the vscode extension will prompt you if you want to load the StateSmith-drawio-plugin:

![image](https://user-images.githubusercontent.com/274012/228710308-5f7f7575-6e7f-4dd8-8eb6-77fc76df0910.png)

Click `Allow` if you trust it. I do :) You can easily review and modify the source.

You should only have to do this once. The vscode-drawio extension will remember your choice. You will, however, get another prompt if you alter the plugin .js file or load a new one.


# Troubleshooting
If you are having trouble getting the plugin to load, double check your paths and also check the [issues](https://github.com/StateSmith/StateSmith-drawio-plugin/issues) page.

If none of that helps, please contact us or open a bug report and we'll do our best to help. You can also use the [draw.io offline app or website](https://github.com/StateSmith/StateSmith-drawio-plugin/wiki/Use-with-app-or-website).

## Developer Tools
You might see a useful error message by opening the vscode `Developer Tools`.

![image](https://user-images.githubusercontent.com/274012/233791416-07ec2dc9-ab8d-4e93-b3ef-130195243f19.png)

Note! On my vscode install, I see a number of errors which are totally unrelated to our plugin. The below image shows messages you should expect to see when you open a draw.io diagram and our StateSmith plugin loads.

![image](https://user-images.githubusercontent.com/274012/233791904-5531b2d5-1b0a-48ee-ad51-e2985863bc2c.png)

*Ugg... I can't believe I have a [typo](https://github.com/StateSmith/StateSmith-drawio-plugin/issues/35) in the above image `StatSmith` 😛*