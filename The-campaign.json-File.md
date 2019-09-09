The `campaign.json` file is kept in the `.dmbinder` folder and specifies the following attributes for your campaign:
- campaignName: The name of your campaign
- sourcePaths: A list of paths to files and/or folders containing the [campaign documents](https://github.com/jsnee/vscode-dmbinder/wiki/Campaign-Documents).
- templatePaths: A list of paths to files and/or folders containing the [template](https://github.com/jsnee/vscode-dmbinder/wiki/Templates-and-Components#template-basics) files.
- componentPaths: A list of paths to files and/or folders containing the [component](https://github.com/jsnee/vscode-dmbinder/wiki/Templates-and-Components#component-basics) files.
- generatorPaths: A list of paths to files and/or folders containing the [generator configuration](https://github.com/jsnee/vscode-dmbinder/wiki/Content-Generation) files.
- outDirectory: A path to a directory to output PDF files when rendered. If omitted, PDF files will be placed in the same directory as the source file it was generated from. (for more information, see [PDF rendering](https://github.com/jsnee/vscode-dmbinder/wiki/PDF-Rendering).)

**NOTE:** Any relative paths (paths starting with "./") used in the `campaign.json` file are relative to the campaign root folder (the folder that the `.dmbinder` folder is *in*, not relative to the `.dmbinder` folder itself).

Below is an example Campaign configuration file:
``` json
{
    "campaignName": "My Cool Campaign",
    "sourcePaths": [
        "./source/"
    ],
    "templatePaths": [
        "./templates/"
    ],
    "componentPaths": [
        "./components/"
    ],
    "generatorPaths": [
        "./generator-sources"
    ],
    "outDirectory": "./out/"
}
```