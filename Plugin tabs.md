# How to add a plugin tab to the species show page
1. Create a species list for the tab
   - csv with 2 columns: scientificName and contentFilePath. More columns are allowed, but these 2 are required.
   - 2nd column name is configurable, see explanation below
   - contentFilePath is the relative file path of the html file; the file content will be loaded into tab 
   - upload the csv to Species List module and create the species list. Name is also not relevant. Only the druid is used to link the species list to the plugin tab.
   - example: 
```csv
commonName,guid,contentFilePath,scientificName
Aalscholver,2481890,ecopedia/aalscholver.html,Phalacrocorax carbo
Aardbeivlinder,8109173,ecopedia/aardbeivlinder.html,Pyrgus malvae
Aasgier,2480696,ecopedia/aasgier.html,Neophron percnopterus
```
2. Add a section under 'tabs' field in config/bie-hub/envs/<environment>/plugin-tabs.json file for the tab, with the following fields:
   - tab: tab ID
   - speciesList:  druid of the species list
   - contentKey: name of the column in the species list csv that contains the content file path (contentFilePath in the example above) 
   - example:
   - ```json
     {
      "tab": "ecopedia",
      "speciesList": "dr63",
      "contentKey": "contentFilePath"
        }
   ```
3. Add the tab ID to show.pluginTabs config value (comma-separated list in case of > 1 tab) in bie-hub.yml file
4. Create assets for the tab
   - set of html files compressed into zip archive 
   - each html file contains the content for 1 species, which will be loaded into the tab when the user clicks on the tab for that species
   - names of the html files should match the contentFilePath values in the species list csv
   - example: for tab ID 'ecopedia', the following html files should be packaged into ecopedia-content.zip file:
     - aalscholver.html
     - aardbeivlinder.html
     - aasgier.html
   - the content must be placed inside this element in the html file:
   ```html
   <div id="quarto-document-content"></div>
   ```
   Only that content will be loaded into the tab, the rest of the html file will be ignored. This is to avoid conflicts with the rest of the page and to ensure that the content is properly styled.
5. Package and deploy the assets
    - the ecopedia-content.zip file should be placed where the static content is server from, currently it is S3:
      - environment: DEV > bucket: inbo-vbp-global-public-artifacts > folder: ecopedia
      - add the following tag to the zip file: tagName: public, tagValue: yes
      - mind the encryption (copy from other files in another plugins' folder)
6. Add the following code snippet to vite.config.js file to make the assets available in the front-end (see how other plugin tabs assets are done):
```javascript
...(await downloadSpeciesPluginTabAssets({
  outputFolder: "./src/ecopedia",
  assetsS3RelativePath: "ecopedia/ecopedia-content.zip",
  assetsFilepath: "./ecopedia-assets.zip",
}))
```
7. Add i18n for the tab label in messages(_*).properties under key label.plugintab.<tab ID>
