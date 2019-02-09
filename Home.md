# pinboard.in bookmarker


![pinboard.in bookmarker logo](pinboard.in_bookmarker_logo.png "pinboard.in bookmarker logo")

pinboard.in bookmarker is a macOS Safari App Extension that allows you to submit links to [pinboard.in](https://pinboard.in/faq/).
 
It supports submitting the URL, title, description, tags, indication if you want to read the page later and if the web link should be public or private.

You can only use the extension if you have a pinboard account and the extension uses your personal API token to submit links.

The extension stores your API token in Keychain, submits web links to pinboard.in and does not share any other information with anyone else.

**pinboard.in bookmarker is not yet available in the App Store but will hopefully be available soon.**


## Getting started

### Configuration

The first thing you have to do is configure your API token.  The API token is unique to your pinboard account, should be kept private, and is used by the extension to add links to your pinboard account. You can find your API token at [pinboard.in](https://pinboard.in) by going to `Settings`-> `Password`.

You configure the API token by opening the `pinboard.in bookmarker.app` application. This will show following window:

![pinboard.in bookmarker config screen](pinboard_bookmarker_config_api_key_missing.png "pinboard.in bookmarker config screen")

Copy you API token, paste it in the API Token field and press the `Update API Token` button.
This will store your API token in the macOS keychain where it can be retrieved by the Safari App extension when submitting links.

The app also allows you to configure default values for 'Read later' and 'Private'.

Next you should enable the Safari extension by openening Safari and going to `Preferences`-> `Extensions` and enable pinboard.in bookmarker.

![Safari extensions disabling/enabling](pinboard_bookmarker_enable_extension.png "Safari extensions disabling/enabling")

### Ready to submit links

After enabling the extension you should see the toolbar button and if you also have configured the API token you should be ready to start submitting web links.

![Safari extensions toolbar button and popover](pinboard_bookmarker_popover.png "Safari extensions toolbar button and popover")

## Contact us

Issues, feature requests or other questions can be submitted using the [github issues functionality](https://github.com/kristofa/pinboard.in_bookmarker/issues).