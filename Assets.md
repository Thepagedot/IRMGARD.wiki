# A few notes on using Assets in IRMGARD
With the introduction of Expansion Files, the Assets used in IRMGARD need to be relocated and accessed differently within the application.

* [Assets location](#assets-location)
* [Accessing Assets](#accessing-assets)
* [Generate Expansion Files](#generate-expansion-files)


## Assets location
Assets in IRMGARD are located in the two directories `Assets` and `MainAssets` now.

`MainAssets` contains a set of __immutable__ asset files that are included in the main expansion file `main.XXX.com.thepagedot.irmgard.obb` during the build.
In the context of the continuous development of IRMGARD it is __discouraged__ to store new files in `MainAssets`.  

Whereas directory `Assets` contains all newly added assets and is the standard location for new assets.
During the build the content of this directory is included in the patch expansion file `patch.XXX.com.thepagedot.irmgard.obb`.

After the completion of a new level with a larger number of new media files, these files can be moved from the directory `Assets` into `MainAssets`.
However, only files that do not change in the future should be moved to `MainAssets`.
For example `*.json` configuration files do frequently change and should not be outsourced to `MainAssets`.


## Accessing Assets
Instead of the usual access via `Android.Content.Res.AssetManager` (`ctx.Assets.Open(string filename)`),
it is now required to only use methods of the helper class `AssetHelper` for accessing assets.

The methods of the class `AssetHelper` are modeled to the currently used methods of the `AssetManager` interface.

The `AssetHelper` class - according to the setting of the flag `Env.UseOBB` - enables the transparent access to the assets regardless of whether they reside in one of the expansion files or directly in the APK.


## Generate Expansion Files
The use and generation of the expansion files is controlled by the two properties `Env.UseOBB` and `<ZipAssets>`.

### Property `Env.UseOBB`
If expansion files should be used, the constant `UseOBB` of helper class `Env` must be set to `true`.
For `Release` builds this value should always be left to `true`.
For `Debug` builds this value should be `false` for testing during development.
To test access to media files within expansion files this value can be set to `true` for `Debug` builds also.

### Property `<ZipAssets>`
The constant `Env.UseOBB` is required to switch between Expansion Files (OBBs) and APK within the app.

The actual generation of the two expansion files is controlled via the flag `<ZipAssets>` in the first `PropertyGroup` of the build file `IRMGARD.csproj`.
 * The setting `<ZipAssets>1</ZipAssets>` generates the two expansion files `main.XXX.com.thepagedot.irmgard.obb` and `patch.XXX.com.thepagedot.irmgard.obb` into folder `IRMGARD/IRMGARD`.
   The version numbers (XXX) for the OBB files are read from the metadata properties `obbMainVersionCode` and `obbPatchVersionCode` of the application from the configuration file `AndroidManifest.xml`.
   In the generated APK the folder `assets` within the APK is left empty.
   Both expansion files are zipped __un__compressed (`ZipLevel="0"`), because the `Android.Media.MediaPlayer` can not access compressed files inside the zip.
 * `<ZipAssets>0</ZipAssets>` prevents the generation of the expansion files and puts the assets from the project folders `MainAssets` and `Assets` together into the destination folder `assets` of the APK.
