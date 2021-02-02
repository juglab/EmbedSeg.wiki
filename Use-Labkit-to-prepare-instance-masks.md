**[Labkit](https://imagej.net/Labkit)** is a `Fiji`-plugin which allows one to prepare instance masks for your images.

### Download `Labkit`
* Start `Fiji` 
* Select `Help>Update`
* Select `Labkit` after clicking on `Manage Update Sites`
* Select `Close`, `Apply changes` and `Ok`
* Restart `Fiji`
* Open an image which you would like to annotate
* Search for `Labkit` in the `Fiji` search bar

<img src="https://user-images.githubusercontent.com/34229641/106533222-05606a00-64f2-11eb-83c7-74c4d2cd4861.gif"  width="800" />

### Prepare annotations 
* Ensure that `override` is selected
* Select `+ Add label`
* Use the `Draw` button (pencil icon) to mark the contour around any one object instance
* Use the `Flood Fill` button (bucket icon) to fill inside this contour
* When all objects have been labeled in the manner above, select `Labeling>Show Labeling in ImageJ` (this pops an instance mask where each object is labeled with a unique id)
* Use `File > Save As > Tiff` in the Fiji menu bar to save your instance mask

<img src="https://user-images.githubusercontent.com/34229641/106534470-6b4df100-64f4-11eb-8c76-600a33de669a.gif"  width="800" />

