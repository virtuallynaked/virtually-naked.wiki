The Importer project converts game assets from their native format to the internal formats used by the Viewer.

_Note: Instead of importing assets, you can also also run the Viewer against pre-imported assets from a build of Virtually Naked that you've downloaded. In which case you can skip this section and proceed to [[Running the Viewer]]._

## Acquiring assets

The Importer reads its source assets from the `source-assets` directory.

Aside from a handful of light-weight assets, most of the source assets are not included with code (either for file-size or licensing reasons). So before running the Importer, you'll first need to acquire some assets and put them in the appropriate place under the `source-assets` directory.

### Daz assets

Daz Assets can be purchased from the [Daz Store](https://www.daz3d.com/shop) and then downloaded from their [Product Library](https://www.daz3d.com/downloader/customer/files). Both "Genesis 3 Female Starter Essentials" and "Genesis 3 Female Genitalia" as well as at least one character are required. At the time of writing, the latest release of Virtually Naked uses the following:
* [Genesis 3 Female Starter Essentials](https://www.daz3d.com/genesis-3-starter-essentials)
* Genesis 3 Female Genitalia (included with Pro bundles; e.g. [Victoria 7 Pro Bundle](https://www.daz3d.com/victoria-7-pro-bundle))
* [Genesis 3 Female Body Morphs](https://www.daz3d.com/genesis-3-female-body-morphs)
* [Genesis 3 Female Head Morphs](https://www.daz3d.com/genesis-3-female-head-morphs)
* [Genesis 3 Female Expressions](https://www.daz3d.com/genesis-3-female-expressions)
* [Eva 7](https://www.daz3d.com/eva-7)
* [Mei Lin 7](https://www.daz3d.com/mei-lin-7)
* [Monique 7](https://www.daz3d.com/monique-7)
* [Rune 7](https://www.daz3d.com/rune-7)
* [Victoria 7](https://www.daz3d.com/victoria-7)
* [Kalea 7](https://www.daz3d.com/kalea-7)
* [Liv Hair for Genesis 3 Females and Genesis 8 Females](https://www.daz3d.com/liv-hair-for-genesis-3-female-s-and-genesis-8-female-s)

Unzip each asset to `source-assets/daz-assets/<product-name-with-spaces-removed>`. **[New in 0.9]** The importer now requires that the asset directory name must match the Daz product name with spaces removed; e.g., "Genesis3FemaleStarterEssentials", "Genesis3FemaleHeadMorphs", etc.

Finally use the [Daz Studio Batch Convert tool](http://docs.daz3d.com/doku.php/public/software/dazstudio/4/referenceguide/interface/action/index/dzbatchconvertpaneaction/start) (Windows > Panes (Tabs) > Batch Convert) to uncompress the DUF files in each asset.

![batch-convert-dialog](assets/batch-convert-dialog.png)

### Environments

The `source-assets/environments` directory contains panoramic HDR images for import. At least one environment is required.

One HDR image appropriate for use as an environment is included with Daz Studio: `%Program Files%\DAZ 3D\DAZStudio4\shaders\iray\resources\DTHDR-RuinsB-500.hdr`.

### Animations

Download the base set of animations [here](assets/mixamo-animations.7z) and unzip into the `source-assets/mixamo-animations` directory.

## Configuring the Importer

The importer gets the list of assets to import from the constants defined in the `Viewer/src/InitialSettings.cs` (which also defines the startup configuration for the Viewer). By default, the 'Ruins B' environment, 'Eva' character, 'Liv' hair, and 'idle' animation are imported. If you don't have one of these assets, change `InitialSettings` to refer to an asset you do have before running the importer; animation and hair can both be set to `null` but environment and character are required.

## Running the Importer

Once your source assets are ready, you can run the Importer project from Visual Studio. It takes the importer roughly 10 minutes to fully import a character, longer if texture compression is turned on.

On subsequent runs, the Importer will skip processing of assets that have already been imported. To force the Importer to re-import an asset, delete the associated files from the `work` directory before running the importer.

## Expected output

If the importer runs successfully, it should create the following files under the work directory:

```
recipes/
    figures/
        genesis-3-female.dat
        genesis-3-female-genitalia.dat
        <active-hair>.dat

content/core/
    environments/
        <active-environment>/
            diffuse.dds
            glossy.dds
    figures/genesis-3-female/
        animations/
            (various *.dat files)
        occlusion/
            occlusion-infos.array
        refinement/
            (...)
        uv-sets/
            (...)
        bone-system-recipe.dat
        channel-system-recipe.dat
        inverter-parameters.dat
        shaper-parameters.dat
        surface-properties.dat

content/<active-character>/
    figures/genesis-3-female/
        material-sets/<active-character>/
            material-settings.dat
        scattering/<active-character>/
            scattering-form-factor-elements.array
            scattering-form-factor-segments.array
        shapes/<active-character>/
            channel-inputs.dat
            occluder-parameters.dat
    textures/
        (various *.dds files)

content/<active-hair-or-outfit>/
    figures/<active-hair-or-clothing>/
        (similar structure to figures/genesis-3-female)
    textures/
        (various *.dds files)
```
