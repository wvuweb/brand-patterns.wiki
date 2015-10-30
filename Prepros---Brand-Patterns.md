# Follow these steps to get Brand Patterns working with Prepros

[Prepros](https://prepros.io/) is a tool that helps us compile Sass, optimize images, has its own server and can use [AutoPrefixer](https://autoprefixer.github.io/) to prefix CSS. It runs on Windows, Mac OSX, and Linux.

  1. Download and install Prepros from https://prepros.io/downloads
  1. Open the app and click "Add Project" in the lower left.
  1. Navigate to your theme in `cleanslate_themes`, select your themes root folder, and hit "Open".
     * If the path to your theme is `~/Sites/cleanslate-themes/my-awesome-theme`, you'd navigate and select `my-awesome-theme` and click "Open".
  1. Prepros will show you a notification that says "Project Added Successfully".
  1. This repository comes with a `prepros.cfg` file out of the box, so you shouldn't have to configure much of anything. Verify this by expanding the `scss` directory and click on `styles.scss` to make sure it's getting output to `stylesheets/styles.css`. It'll tell you your output path on the right after clicking on the file.
  1. Congrats, you're ready to start working!
 

## Extra Credit:

  * Once [hammer-vm](https://github.com/wvuweb/hammer-vm) is running, click "Preview > Open Live Preview" to enable live reload capability on save.
  * To optimize images in Prepros, click the image and hit "Process File"
  * Turn on AutoPrefixer by selecting `styles.scss` and clicking "Auto Prefix CSS" on the right.