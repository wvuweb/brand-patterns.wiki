# Follow these steps to get Brand Patterns working with CodeKit

[CodeKit](http://incident57.com/codekit/) is a tool that helps us compile Sass, optimize images, has its own server and can use [AutoPrefixer](https://autoprefixer.github.io/) to prefix CSS. It runs on Mac OSX.

  1. Download and install CodeKit from its site: http://incident57.com/codekit/help.html
  1. Open CodeKit and click "File > New Project" from the top left menu in OSX.
  1. Navigate to your theme in `cleanslate_themes`, select your theme's root folder, and hit "Add Project".
     * If the path to your theme is `~/Sites/cleanslate-themes/my-awesome-theme`, you'd navigate and select `my-awesome-theme` and click "Add Project".
  1. This repository comes with a `config.codekit` file out of the box, so you shouldn't have to configure anything. Double check that `styles.scss` compiles by expanding the `scss` folder and clicking `styles.scss` then "Compile" on the right. If it does, congrats! You're ready to start working.
 

## Extra Credit:

  * CodeKit has a plethora of options available for you to configure in the app. [Read the docs](http://incident57.com/codekit/help.html) to see what you can do.
  * Hit the "Preview" button on the right to enable live reload via CodeKit.
  * Click on `styles.scss` and then check "Run AutoPrefixer on this file" to use AutoPrefixer.