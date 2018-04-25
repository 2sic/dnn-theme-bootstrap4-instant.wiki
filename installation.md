# Installation

## Pre-Requisites

1. To start, you'll need a running instance of the CMS DNN.
2. Then you should decide if you want to put the themen in Shared Area or Only This Portal  
We recommend that you place this in your shared `/Portals/_default` area, but you can also put it into your specific portal, like `/Portals/0/`. The following 2 examples assume you want to put it into \_default.

## Installing the Theme

### Option 1: DNN Extension Install

You can install the skin as a DNN-Extension (but you don't have to). The net result is similar, but if you're not into git/npm, then this is better. If you're versed with git, I would skip this.

1. Download the skin-extension package from the [latest release](https://github.com/2sic/dnn-theme-bootstrap4-instant/releases/latest)
1. log into your dnn as host-user (so you can install extensions)
1. go to _either_ **Host** (shared) _or_ **Admin** (this portal only) > **Extensions** > **Install Extension Wizard**
1. add the skin-package, upload, go through the dialogs...done
1. the skin package works great with the [invisible container](https://github.com/2sic/dnn-container-invisible) which will be installed automatically when you install the theme.

### Option 2: Quick-Install Using Git Command

This assumes that you already have git installed on your pc and that you kind of have an idea what git is :)

1. In your file explorer, go to `/Portals/_default/` (shared) or `/Portals/[your-portal-id]` (this portal only), then shift-right-click on the `Skins` folder and choose _Open Command Window Here_. You should now have a command-line on that folder.
2. Run this command (and rename `InstantB4` to whatever you want): 
```
git clone https://github.com/2sic/dnn-theme-bootstrap4-instant "InstantB4"
```

This will get the latest copy of this skin/theme and place it in the right folder. You can now use it in any layout you want. 

### Option 3: Installing using Windows File Explorer

1. In your file explorer, go to `/Portals/_default/Skins/` (or `/Portals/[your-portal-id]/Skins/` for single-portal install
2. Create a new folder, call it `InstantB4` or whatever you want to call this skin. You should now have  
`/Portals/_default/Skins/InstantB4/`
3. all files from [this package](https://github.com/2sic/dnn-theme-bootstrap4-instant/archive/master.zip) into that folder. You should now have  
`/Portals/_default/Skins/InstantB4/` with lots of files/folders

You can now use the skin/theme wherever you want.

## Installing the Perfect Container

Ideally you will install this together with the [Invisible Container](https://github.com/2sic/dnn-container-invisible), as it's perfectly designed to stay out of the way, so your design can excel. If you installed the theme through the DNN extension, this will already be done for you.

## Configuring a Site to Use this Skin by Default

1. Go to the **Admin** > **Site Settings** > tab **Basic Settings** > Accordeon **Appearence**
1. In the dropdown **Site Skin** choose this skin
1. If you have downloaded the invisible container, also set that in the **Site Container**

## Result after Installation

After installing, this is what you should see this in your DNN:

<img width="100%" src="./assets/screenshot-initial-install.png?v=2">

## Installing Build Tools (Node, Gulp)
Customization of the theme is extremely efficient and requires the automation tools which will do this for you. These tools are standard in the open-source development community, but many developers with a DNN or Microsoft background are not yet experienced. So here the brief things you need to know and install.

1. First, install [Node](https://nodejs.org/en/download/) which will also install NPM (the tool-installation-manager) for you.
2. Using NPM, [Gulp](http://gulpjs.com/), and [Sass](http://sass-lang.com/)   by running these commands:  
   ```
   npm install --global gulp-cli
   npm install --global gulp
   npm install --global gulp-sass
   ```

## Installing Dependencies (raw Bootstrap, etc. )

When you make changes to the variables and styles the system will re-compile all the CSS, and for this it needs dependencies. These are like libraries which are compiled into the result when you make changes. We'll retrieve them using _NPM_ which we just installed before. In the main skin folder, just run: 
```
npm install
```

## Next Step: Customize

If you got this far, you have a working copy of everything, and now it's time to customize it within minutes to your needs. Continue on [Basic Customization](customize-and-redesign).