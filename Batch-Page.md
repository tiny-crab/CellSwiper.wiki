Users of CellSwiper annotate images in a _batch_. A batch is a just a named set of images to all be classified together. Adding a batch to CellSwiper to allow users to begin annotating it can be done from the Add Batch page, reachable from either the Add New Batch button on the home screen or [here](http://cellswiper.cs.spu.edu/add-directory)

Batches are created from folders of images. In the serverinfo.json file, the field `data_dir` should be the filepath of the parent directory for where the folders to be turned into batches are stored. The server will then load all subfolders of `data_dir` as autocomplete options for the text field on the Add Batch Page. This helps you easily find the folder that you're looking for

Type in or select from the dropdown the folder that you want to turn into a batch into the text field at the top of the page. Either click "Add" to add that folder as a batch, or "Add subfolders as batches" to add all direct subfolders of your selected folder as individual batches. When you add a folder, a tiny form appears on the page. The batch has *not* been created yet.

Next, for each batch you want to add, enter the name of the batch into the text field in the form. This is the display name for the batch that will be displayed to the user. You can also check the "Add recursively" option. By default, only images within the folder will be added. If the box is checked, then it will also recursively add all images in all subfolders of the folder to the batch.

Click the "Create" button to submit the batch to be added to CellSwiper. This can have 3 results:
1. "Success": The batch was created with no errors, and can now be annotated by users
2. "Error": The batch was still created successfully, but some images were not added due to various errors. Clicking on the image names will bring up the exact error for each
3. "Failed": The batch was not created. This can either be because no images were found in the folder, the folder path could not be reached, or for various other reasons