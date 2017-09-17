The Viewer project is the app that displays content on the Viewer project. The Viewer can be configured either load content from the `work` directory that the Importer imports to, or from pre-imported archive included with a build of Virtually Naked you've downloaded.

### Configuring the Viewer to use pre-imported assets from a downloaded build
1. Open the project properties for the Viewer project in Visual Studio.
2. Switch to the Debug tab.
3. Set the --data command line argument to point to the `data.archive` file from a build you've.

![Viewer project settings: pre-imported assets](assets/viewer-project-settings-pre-imported.png)

### Configuring the Viewer to use assets from the Importer
1. [Run the importer.](Importing-Assets)
2. Open the project properties for the Viewer project in Visual Studio.
3. Switch to the Debug tab.
4. Set the --data command line argument to point to the `work` directory in your repository working tree.

![Viewer project settings: assets from importer](assets/viewer-project-settings-from-importer.png)