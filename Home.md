# tgm_copyright
### What does it do?
This extension provides three different ways to represent the copyright of files.

You can add a subtitle to every image file reference in the frontend, showing them as a wole list in your imprint or generating a xml-sitemap. It's working like title- or description-fields (including a way to override from the file metadata).

It adds a field named "copyright" to every image file reference (imageOverlayPalette) to set it's copyright-text as shown in the picture below:
![](https://github.com/teamgeist/tgm_copyright/blob/master/doc/fileref-copyright.png)



### Installation:
1. Download and install the extension from the [TYPO3 Extension Repository (TER)](https://typo3.org/extensions/repository/view/tgm_copyright) or via extension manager in your backend.
2. Include the static TypoScript to your preferred page (root-page is recommended).
3. Configure specific values in the constant editor if you want (see below).
4. Add a copyright to an image in each file reference or in the filelist.



### Plugin settings:
With this extension, you can add every copyright as a list into your imprint. Simply add a new plugin ("Picture Copyright List") on a page where ever you want. That's all, nothing more to do.

It'll show the title (or name) of each picture with it's copyright-text and links it to the page where it's used (based on Extbase and Fluid).



### TypoScript constants:
* "_plugin.tx_tgmcopyright_main.settings.rootlines_"
  * Starting root page-ids to take the copyright references from. All values are comma-separated, empty is equal to all rootlines.
* "_plugin.tx_tgmcopyright_main.settings.showCopyright_"
  * Whether the copyright should display below images or not.
* "_plugin.tx_tgmcopyright_main.settings.createSitemap_"
  * Generate an image sitemap on "yourdomain.tld/?type=1458065166".



### Templating:
You can provide your own templates for the output by changing the constants.

To change the copyright text below images (if enabled), just change the following line to your imaginations:

`tt_content.image.20.rendering.singleNoCaption.singleStdWrap.append.dataWrap = <p class="copyright">© |</p>`



### Google Image Sitemap XML:
By default, the extension will create an Image Sitemap on "yourdomain.tld/?type=1458065166". It contains all images (including files without a copyright) used on the given rootlines. For now, only images with relations to the tables "pages" and "tt_content" are represent in the sitemap. A feature to include also other records, e. g. from extensions like "news", is planned.

You can disable the sitemap-feature in the constant editor.



### Issues and ToDo'S:
* Display of image copyrights in the frontend is for "css_styled_content" only. "fluid_styled_content"-support will be added soon.
* Adds an extension setting to make the copyright field required.
* The extension won't display pictures from workspaces in the list-plugin.
* When upgrading from older versions, you probably have to clear the cache in the "InstallTool" to enable the image sitemap page.
* Feature to include other records, e. g. frome extensions like "news".



### Changelog:
Full changelog is available here: https://github.com/teamgeist/tgm_copyright/commits/master