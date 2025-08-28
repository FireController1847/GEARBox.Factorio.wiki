The IconProcessor utility is designed to unify the process of making picture icons in the same style as the PictureProcessor, so they can be done in the same place at the same time.

## How to Use

The IconProcessor is an extremely simple application and only has one functionality. The structure of the command is as follows:

```console
Description:
  A utility for processing icons for Factorio mods.

Usage:
  IconProcessor <texture> [options]

Arguments:
  <texture>  The base texture file to be converted into an icon set.

Options:
  -?, -h, --help  Show help and usage information
  --version       Show version information\
```

Example usage is as follows:

```ps1
.\IconProcessor ./WoodenFence/wooden-fence-icon.png
```

## Example Usage

### 1) The File Structure

For the following example, our directory structure will look as follows:

```console
Graphics/
    IconProcessor.exe
    WoodenFence/
        wooden-fence-icon.png
```

We could assume we have the following 3D model export, which would represent the `wooden-fence-icon.png`:

<img width="256" height="256" alt="wooden-fence-icon" src="https://github.com/user-attachments/assets/139d5218-2152-4ade-a7db-754082f0540d" />

### 2) Processing

To use the command, we would execute it as follows:

```ps1
.\IconProcessor ./WoodenFence/wooden-fence-icon.png
```

### 3) Understanding the Output

The output of our command will appear as follows:

```console
Loaded image: [fullpath]\Graphics\WoodenFence\wooden-fence-icon.png (2048x2048)
Trimmed whitespace, cropped image to: 880x810
Warning: The trimmed image is not square (difference: 70px). The icon may not appear as expected.
Resized image to: 60x60 with padding 2
Generated icon layer: 64x64 at position 2,2
Resized image to: 28x28 with padding 2
Generated icon layer: 32x32 at position 66,2
Resized image to: 12x12 with padding 2
Generated icon layer: 16x16 at position 98,2
Resized image to: 4x4 with padding 2
Generated icon layer: 8x8 at position 114,2
```

And the icon file will be written to disk:

**wooden-fence-icon-processed.png**

<img width="120" height="64" alt="wooden-fence-icon-processed" src="https://github.com/user-attachments/assets/77185ba7-de09-4b12-9be1-8e04f20b7a84" />

This file can be used directly in a Factorio mod, like so:

```js
{
    type = "wall",
    name = "wooden-fence",
    icon = "__ourmod__/wooden-fence-icon.png",
}
```