![ABT Banner](http://i.imgur.com/UxBG7NB.png)
# Documentation

### Adding References
- [Adding references automatically](#adding-references-automatically)
- [Adding references manually](#adding-references-manually)
- [Adding webpage references automatically using URL](#adding-webpage-references-automatically-using-url)
- [Adding references using RIS file](#adding-references-using-ris-file)

### Removing References
- [Removing one or more single references](#removing-one-or-more-single-references)
- [Removing all references](#removing-all-references)

### Citing References
- [Citing references at the same time the reference is added](#citing-references-at-the-same-time-the-reference-is-added)
- [Citing references after the reference has been added](#citing-references-after-the-reference-has-been-added)
- [Adding additional references to existing citation blocks](#adding-additional-references-to-existing-citation-blocks)

### Citation Styles
- [Changing citation style](#changing-citation-style)
- [Using a custom citation style](#using-a-custom-citation-style)

### Static Publication Lists
- [Inserting static publication lists](#inserting-static-publication-lists)
- [Adding references to existing static publication lists](#adding-references-to-existing-static-publication-lists)
- [Removing static publication lists](#removing-static-publication-lists)

### Miscellaneous
- [Pinning reference list](#pinning-reference-list)
- [Changing citation number or position](#changing-citation-number-or-position)

### Keyboard Shortcuts

> Feel free to request more!

PC/Linux | Mac | Action
----|----|----
<kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>r</kbd> | <kbd>cmd</kbd> + <kbd>alt</kbd> + <kbd>r</kbd> | Open the `Add References` menu
<kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>p</kbd> | <kbd>cmd</kbd> + <kbd>alt</kbd> + <kbd>p</kbd> | Pin/Unpin reference list
<kbd>ctrl</kbd> + <kbd>z</kbd> | <kbd>cmd</kbd> + <kbd>z</kbd> | Undo last change

### Tips 'n Tricks
- Double click on `Cited Items` or `Uncited Items` to fully expand that list while simultaneously collapsing the other.

----

### Adding references automatically

1. Click `Add References to Reference List` button [\[1b\]](#visual-aids).
2. Type a _comma-separated_ list of one or more PMIDs or DOIs in the window that pops up [\[3\]](#visual-aids).
3. Click `Add Reference` [\[3c\]](#visual-aids).

### Adding references manually
1. Click `Add References to Reference List` button [\[1b\]](#visual-aids).
2. Click `Add Manually` button [\[3a\]](#visual-aids).
3. Select your citation type from the dropdown list on the top [\[4a\]](#visual-aids).
4. Fill out the details for as many contributors as you are able to.
    - If another contributor is needed, click `Add Another` [\[4b\]](#visual-aids), choose the contributor type [\[4c\]](#visual-aids), and fill out his/her details. These contributors should be written **in order**.
    - If you need to remove a contributor, click the `x` button beside the contributor's name [\[4d\]](#visual-aids).
4. Fill out as much information about the reference as you can in the form below. Items highlighted in red are mandatory.
6. When finished, click `Add Reference`.

### Adding webpage references automatically using URL
> **Note:** Some webpages actively prevent metadata scraping. These sites will not work (and you'll receive an error message letting you know). Additionally, sites behind a paywall will not work (e.g. www.wsj.com).

1. Click `Add References to Reference List` button [\[1b\]](#visual-aids).
2. Click `Add Manually` button [\[3a\]](#visual-aids).
3. Enter the URL for the desired webpage in the `Autocite` input field and click `Search` or press <kbd>Enter</kbd>.
4. The fields will then become populated with all the information the plugin was able to scrape from the web page (be sure to double-check this information for accuracy).
5. When finished, click `Add Reference`.

### Adding references using RIS file
> **Note:** Currently, users are able to import entire reference lists using the widely available [RIS format](http://referencemanager.com/training/ris-format). This section assumes that you have already exported a `.ris` file from your reference manager, PubMed, or some other web service.

1. Click the "hamburger menu" icon to open the secondary menu [\[1e\]](#visual-aids).
2. Click the `Import references from RIS file` button [\[2a\]](#visual-aids).
3. Click the `Choose File` button [\[5a\]](#visual-aids) and select your `.ris` file.
4. Click `Import` [\[5b\]](#visual-aids) to import the references to your `uncited` list.

---

### Removing one or more single references
> **Note:** This action will delete references from your reference list, your bibliography, and all locations where it has been cited in the document. It will also adjust your inline citation numbers in your document automatically after the action has taken place.

1. Click on one or more references in either the `Cited Items` or `Uncited Items` lists to select them. Selected items have a blue left border [\[6a,6b\]](#visual-aids)
2. Click `Remove selected items from reference list` to remove the selected references [\[1c\]](#visual-aids).

### Removing all references
> **Note:** This is the **single-most destructive action** that you can perform. Be very cautious when doing this as it will delete all traces of references that you have added to your reference list, document, and bibliography.

1. Click the "hamburger menu" button to expose the secondary menu [\[1e\]](#visual-aids).
2. Click the `Delete all references` button [\[2c\]](#visual-aids).

---

### Citing references at the same time the reference is added
1. Be sure the carat is located at the postion that you want your citation added in the document.
2. Follow the same instructions for [adding references automatically](#adding-references-automatically) or [adding references manually](#adding-references-manually).
3. Just before clicking `Add Reference` in the final step, be sure that the `Attach Inline` checkbox [\[3d\]](#visual-aids) is checked.

### Citing references after the reference has been added
> **Note:** References cited from the **Uncited List** will be brought into the cited list automatically as they are cited.

1. Be sure the carat is located at the postion that you want your citation added in the document.
2. Select all items that you'd like to cite at the current position (selected items have a blue left border [\[6a,6b\]](#visual-aids)).
3. Click `Insert Selected References` [\[1a\]](#visual-aids).

### Adding additional references to existing citation blocks
1. Click the citation block to select it.
2. Select all additional items that you'd like to add to the citation block in the reference list.
3. Click `Insert Selected References` [\[1a\]](#visual-aids).

---

### Changing citation style
##### Permanently
1. Navigate to the Academic Blogger's Toolkit options menu by clicking `Settings -> Academic Blogger's Toolkit` in the WordPress sidebar.
2. Choose a citation style from the dropdown menu.
3. Click `Update`.

##### For a single document
> **Note:** Changing the citation style in the document will automatically adjust inline citations and the bibliography to match the newly chosen citation style.


1. Click the "hamburger menu" button to expose the secondary menu [\[1e\]](#visual-aids).
2. Choose a citation style from the dropdown menu [\[2f\]](#visual-aids).

### Using a custom citation style
1. Visit [this link](http://editor.citationstyles.org/about/) to create a fully custom citation style, or make tweaks to an existing style. Documentation for this service can be [found here](https://github.com/citation-style-language/csl-editor/wiki/User-guide-for-the-CSL-Editor).
2. After creating your citation style, select `Style -> Save Style` in the toolbar.
    <p align="center"><img src="http://i.imgur.com/OdhgxHw.png" alt="Save CSL Style" width="50%" /></p>
3. In the next window that pops up, select `Save to Disk` to save to your computer.
    <p align="center"><img src="http://i.imgur.com/nvhl3dD.png?1" alt="CSL Save to Disk" width="50%" /></p>
4. Upload the file to your WordPress site using the WordPress Media Manager and copy the direct URL to the file.
    <p align="center"><img src="http://i.imgur.com/cQ4mZbs.png?1" alt="Upload Custom CSL" width="75%" /></p>
5. Paste the URL in the field shown below.
    <p align="center"><img src="http://i.imgur.com/Ay1G01f.png?1" alt="Paste Custom CSL URL" width="75%" /></p>

    > **Note:** Selecting the radio button labelled `Use custom citation style by default` is completely optional. If checked, then the style will automatically be used as default for new posts. If not, you will still be able to choose the style from the reference list.
6. Click Update.

    > **Note:** The URL will be verified by the plugin and converted from a URL to a path automatically. In other words, if you notice that the URL changes after clicking the Update button, that means everything worked!
7. The custom style will now be accessible from the reference list.
    <p align="center"><img src="http://i.imgur.com/SrFiimQ.png" alt="Custom Style Reference List" width="300px" /></p>

---

### Inserting static publication lists
> **Note:** Once a static publication list is inserted in the document, it will persist exactly the same state until manually deleted. See [this issue comment](https://github.com/dsifford/academic-bloggers-toolkit/issues/123#issuecomment-243014419) for a more information on this. 

1. Be sure the carat is located in the position where you'd like the static publication list to be placed in your document.
2. Click on one or more references in either the `Cited Items` or `Uncited Items` lists to select them. Selected items have a blue left border. [\[6a,6b\]](#visual-aids)
3. Click the "hamburger menu" button [\[1e\]](#visual-aids) to open the menu.
4. Click the "Insert Static Publication List" icon. [\[2d\]](#visual-aids)

### Adding references to existing static publication lists

1. Click an existing publication list to select to.
2. Select all additional references that you'd like to the selected publication list from the reference list.
3. Click the "hamburger menu" button [\[1e\]](#visual-aids) to open the menu.
4. Click the "Insert Static Publication List" icon to insert the selected references into the selected static publication list. [\[2d\]](#visual-aids) 

### Removing static publication lists

1. Click the publication list that you'd like to remove with your mouse to select it.
2. Press <kbd>backspace</kbd> or <kbd>delete</kbd> to remove it.

---

### Pinning reference list
1. Click the pin icon [\[1d\]](#visual-aids) to toggle floating mode.

> **Note:** During floating mode, the reference list will be resized dynamically to fit within the boundaries of your screen. This is by design. Without this, you would not be able to reach items below the lower margin of your screen.

### Changing citation number or position

<p align="center"><img src="http://i.imgur.com/OTBmHhE.png" alt="DO NOT DO THIS" /></p>

The citation processor automatically sorts and inserts your citations based on how they are supposed to be sorted by your chosen citation style. In other words, each time that a citation is added to your document, ___EVERY___ citation within the document is checked and updated, where appropriate. **If you attempt to move around citation numbers or alter the HTML generated by the processor in any way, the processor will fail**.

If you find that the citation ordering is not the way that you like it, [choose a different citation style](http://editor.citationstyles.org/searchByExample/).


## Visual Aids

|# |Image |
|----|----|
|**1.**| <br/><p align="center"><img src="http://i.imgur.com/BhjkkIV.png?1" width="50%" alt="Reference List Main Menu" /></p>
|**2.**| <br/><p align="center"><img src="http://i.imgur.com/jkgwTHe.png?1" width="50%" alt="Secondary Menu" /></p>
|**3.**| <br/><p align="center"><img src="http://i.imgur.com/BYIBejN.png?1" alt="Automatic Reference Insertion" width="75%" /></p>
|**4.**| <br/><p align="center"><img src="http://i.imgur.com/dClo8fs.png?1" alt="Manual Reference Window" width="50%" /></p>
|**5.**| <br/><p align="center"><img src="http://i.imgur.com/r00LD73.png?1" alt="RIS Import Menu" width="75%" /></p>
|**6.**| <br/><p align="center"><img src="http://i.imgur.com/o9p5biN.png?1" alt="Cited and Uncited Lists" height="400px" /></p>