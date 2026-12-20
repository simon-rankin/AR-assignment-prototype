# AR piece template

This template turns your printed image into an augmented reality piece. When someone points their phone at your print, your animated layers appear in space above it, with sound.

You only need to change files. You don't need to write code.

## What goes where

`target/` holds your target file (`target.mind`). This is made from your printed image.

`layers/` holds your animated layers as MP4 files.

`sound.m4a` is your soundtrack. Replace it with your own (.m4a or .mp3).

`config.json` tells the template which files to use and how far each layer sits above the print.

Leave `index.html` alone.

## Step 1. Export your layers

Each layer is one MP4 file with the colour in the top half and the transparency in the bottom half. Use the stacked export comp supplied in Canvas. Keep layers square (for example 1024 × 2048 for the stacked file), 25 fps, H.264, and between 4 and 10 seconds. Make each one loop.

Keep files small. Aim for under 5 MB per layer so the piece loads quickly on a phone.

## Step 2. Make your target file

Open the MindAR image compiler: https://hiukim.github.io/mind-ar-js-doc/tools/compile

Upload a JPG or PNG of your printed design. Click Start, wait, then click Download. Rename the file to `target.mind`.

Images with lots of detail and contrast track best. Large flat areas of colour and repeating patterns track badly.

## Step 3. Edit config.json

Open `config.json` on GitHub and click the pencil icon to edit it. It looks like this:

```
{
  "title": "My AR piece",
  "target": "target/target.mind",
  "sound": "sound.m4a",
  "layers": [
    { "video": "layers/layer-1.mp4", "depth": 0.0,  "size": 1.0 },
    { "video": "layers/layer-2.mp4", "depth": 0.15, "size": 0.9 },
    { "video": "layers/layer-3.mp4", "depth": 0.3,  "size": 0.6 }
  ]
}
```

`title` is the name of your piece.

`target` points to your target file. Change it to `target/target.mind`.

`depth` is how far the layer floats above the print. 0 sits on the print. 1 is the width of the print away. Small numbers like 0.1 to 0.5 work best.

`size` is the layer's width compared with the print. 1 is the same width as the print.

List your layers from back to front. You can have between two and eight. Every line except the last one in the list ends with a comma.

## Step 4. Upload your files

On your copy of the repository, click Add file, then Upload files. Drag your layers into the `layers` folder, your target into the `target` folder, and your sound file into the main folder. Use the same file names as in `config.json`. Click Commit changes.

## Step 5. Publish

Go to Settings, then Pages. Under Branch, choose `main` and click Save. After a minute or two, your link appears at the top of that page. It looks like `https://yourname.github.io/ar-piece/`.

Open the link on your phone, tap Start, allow the camera, and point it at your print.

## If something goes wrong

If the page says it could not load config.json, check for a missing or extra comma.

If a layer doesn't appear, check its file name matches `config.json` exactly, including capitals.

If nothing appears over your print, recompile your target from the exact image you printed.
