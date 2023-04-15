# Install vscode draw.io extension
Install vscode draw.io extension: https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio

# Setup vscode project to use StateSmith-drawio-plugin
Download the StateSmith plugin file you want to use from https://github.com/StateSmith/StateSmith-drawio-plugin/releases

Look under assets and select the .js file.

<details>
  <summary>Click here to see gif</summary>

![getting-the-asset](https://user-images.githubusercontent.com/274012/232241943-4a2dbd05-95d1-44a9-9385-e431aa4ec16b.gif)

</details>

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

Click `Allow` if you trust it. I do :)

You should only have to do this once. The vscode-drawio extension will remember your choice. You will, however, get another prompt if you alter the plugin .js file or load a new one.

