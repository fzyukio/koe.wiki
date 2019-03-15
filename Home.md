![](https://i.ibb.co/TwsRZnt/Koe-Logo-In-Circle-with-Word-next-to-it-SMALLER3.png)

Table of Contents
=================
- [What is _Koe_?](#what-is-koe)
- [Why use _Koe_?](#why-use-koe)
- [Overview of _Koe_ workflow](#overview-of-koe-workflow)
- [Navigating _Koe_](#navigating-koe-)
- [Create an account](#create-an-account)
- [Create a new database](#create-a-new-database)
- [Add collaborators to a database](#add-collaborators-to-a-database)
- [Set database restore points](#set-database-restore-points)
- [Upload songs](#upload-songs)
- [Upload raw recordings and divide into songs](#upload-raw-recordings-and-divide-into-songs)
- [Segment songs into units](#segment-songs-into-units)
- [Extract unit features](#extract-unit-features)
- [Construct ordination](#construct-ordination)
- [View interactive ordination and classify units](#view-interactive-ordination-and-classify-units)
- [Calculate similarity](#calculate-similarity)
- [View interactive unit table and classify units](#view-interactive-unit-table-and-classify-units)
  * [Sorting by columns](#sorting-by-columns)
  * [Classifying](#classifying)
- [Exemplars](#exemplars)
- [Filtering](#filtering)
- [View all songs](#view-all-songs)
- [Mine sequence structure](#mine-sequence-structure)
- [Visualise sequence structure as a network](#visualise-sequence-structure-as-a-network)
- [Exporting your data](#exporting-your-data)
- [Copy songs to another database](#copy-songs-to-another-database)
- [Make database subsets (collections)](#make-database-subsets--collections-)
- [Analysis Tutorial: Case Study of NZ bellbird song](#analysis-tutorial-case-study-of-nz-bellbird-song)
    + [Getting started](#getting-started)
    + [Trying out the filter](#trying-out-the-filter)
  * [What is the overall unit diversity for male and female bellbirds across all seven sites?](#what-is-the-overall-unit-diversity-for-male-and-female-bellbirds-across-all-seven-sites-)
    + [Find the total number of classes](#find-the-total-number-of-classes)
    + [Make a database subset for males](#make-a-database-subset-for-males)
    + [Make a database subset for females](#make-a-database-subset-for-females)
    + [Find how many classes are sung by males](#find-how-many-classes-are-sung-by-males)
    + [Find how many classes are sung by females](#find-how-many-classes-are-sung-by-females)
    + [Calculating repertoire overlap](#calculating-repertoire-overlap)
  * [How many male unit types are now shared between Tawharanui and source population Hauturu?](#how-many-male-unit-types-are-now-shared-between-tawharanui-and-source-population-hauturu-)
    + [Make a subset for males on LBI](#make-a-subset-for-males-on-lbi)
    + [Make a subset for males on TAW](#make-a-subset-for-males-on-taw)
    + [Find repertoire size for males on LBI](#find-repertoire-size-for-males-on-lbi)
    + [Find repertoire size for males on TAW](#find-repertoire-size-for-males-on-taw)
    + [Calculate LBI-TAW repertoire overlap](#calculate-lbi-taw-repertoire-overlap)
  * [Evaluating song structure in bellbirds](#evaluating-song-structure-in-bellbirds)
    + [Make a subset collection for *males* on TMI:](#make-a-subset-collection-for--males--on-tmi-)
    + [Make a subset collection for *females* on TMI:](#make-a-subset-collection-for--females--on-tmi-)
    + [Produce cSPADE table and network for *males* on TMI:](#produce-cspade-table-and-network-for-males-on-tmi-)
    + [Produce cSPADE table and network for *females* on TMI:](#produce-cspade-table-and-network-for-females-on-tmi-)
    + [Compare male and female networks](#compare-male-and-female-networks)
    + [Explore male cSPADE table](#explore-male-cspade-table)
    + [Explore female cSPADE table](#explore-female-cspade-table)
  * [Tutorial conclusions](#tutorial-conclusions)



# What is _Koe_?
[Back to table of contents](#table-of-contents)

_Koe_ (Japanese for 'voice') is web-based software for analysing animal vocalisations. It features tools for visualising, segmenting, measuring, classifying, filtering and exporting acoustic units, and analysing sequence structure (syntax). It is an end-to-end acoustic database solution suitable for any animal species with distinct acoustic units.

You can use it on any device at [koe.io.ac.nz](https://koe.io.ac.nz), which makes it ideal for collaboration, education, and citizen science. For a quick overview and demonstration of program features, see [this video](https://www.youtube.com/watch?v=0RaLAJim_PA):

![Koe overview video](https://img.youtube.com/vi/0RaLAJim_PA/0.jpg)](https://www.youtube.com/watch?v=0RaLAJim_PA)

# Why use _Koe_?
[Back to table of contents](#table-of-contents)

Acoustic communication is fundamental to the behaviour of many species. If we want to understand animal behaviour we need tools that allow us to objectively examine the details of vocalisations. What information are they sharing, and how is it encoded?

Often, acoustic communication is structured as a temporal sequence of distinct acoustic units (e.g. syllables), where information is encoded in the types of units and sometimes their temporal arrangement (syntax). In such cases, this is the flowchart for acoustic analysis:

![Bioacoustics process](https://i.ibb.co/YXmS36F/bioacoustic-process-pp.png)

Classification is a key step, because once you have a dataset of labelled units, you can analyse repertoire size and sequence structure and compare between individuals, sexes, sites, and seasons.

Manual classification by human eye and ear remains the primary and most reliable method for most species, but is hindered by a lack of tools, especially for large and diverse datasets.

That’s where _Koe_ comes in. By facilitating large-scale, high-resolution classification and analysis of acoustic units, _Koe_ opens up many possibilities for bioacoustics research.

# Overview of _Koe_ workflow
[Back to table of contents](#table-of-contents)

We designed the _Koe_  workflow to be intuitive and flexible. Here is a suggested workflow:
 
![_Koe_ workflow](https://i.ibb.co/w4tNkZ5/workflow-SMALL.png)

* **Import** raw recordings and divide into “songs” (vocalisation bouts), then **segment songs** into their constituent acoustic units. 

* You can **extract acoustic features** from units. These features are used to calculate unit similarity and expedite classification in two ways: through interactive ordination, and similarity indices.

* **Interactive ordination** is a major time saver for classification. The user can encircle groups of points on the ordination to see spectrograms, hear playback, and bulk-label groups of units. Harnessing the interactive ordination in conjunction with human audio-visual perception, this technique offers a major advance in both speed and robustness over existing acoustic classification methods.

* Units can also be viewed as an **interactive unit table**. A key feature of the unit table is the **similarity index**, which lets you sort by acoustic similarity. Because similar-sounding units are grouped together, units can easily be selected in bulk and classified.

* A **catalogue of class exemplars** is generated automatically, displaying up to 10 randomly chosen exemplars for each class, which serves as a useful reference during classification.

* _Koe_ gives you full control of your databases, allowing you to **add collaborators** and set permission levels. This makes it straightforward to conduct a classification validation experiment: grant judges labelling access to your database, and once they have independently classified the units, compile their labels to examine concordance.

* Once units have been classified, songs can be visualised as sequences of unit labels; you can filter by sequence to identify all instances of a specific song type, for example. You can also **mine sequence structure** in detail with association rule algorithms and network visualisations.

* **Export data** from any program view as csv.


# Navigating _Koe_
[Back to table of contents](#table-of-contents)

In _Koe_, on the left of the screen is a sidebar with program controls. At the top of the sidebar are User account controls for logging out / switching user; beneath that are controls specific to the active view. And beneath that is the workflow navigation pane with buttons to access different program views, labelled according to their function. 
 
![Sidebar](https://i.ibb.co/gdV4Pjc/Side-Bar-SMALLER.png)

# Create an account
[Back to table of contents](#table-of-contents)

Go to [koe.io.ac.nz](https://koe.io.ac.nz), click on **sign up** to register an account. 


![](https://i.ibb.co/Svw16Pm/Sign-Up-Clicker.png)

 Use invitation code `FRIEND-OF-KOE`.
 Choose a username, input your name and email address for purposes of _Koe_ support correspondence, and choose a password. (We will never share your information with anyone).
  
![](https://i.ibb.co/3TRQ167/Sign-Up-Code.png)


# Create a new database
[Back to table of contents](#table-of-contents)

Under Manage your database, click **New database** to create a new database.
 

![](https://i.ibb.co/0fSKJj6/Manage-Database.png)

# Add collaborators to a database
[Back to table of contents](#table-of-contents)

You can add collaborators at any stage. 

1. Click on _Manage your database_.

2.  Select the round checkbox of the database you want to add collaborators to.

3. Click **Add collaborator** and Type the _Koe_ username or _Koe_ account email address of your intended collaborator. 

4. Once added, you can set their permission level by double-clicking the **Permission** cell next to their username. 

![](https://i.ibb.co/drg4pMf/Manage-Database-Add-Collaborators.png)


From lowest to highest permission level: View, Annotate, Import data, Copy files, Add files, Modify segmentation, Delete files, Assign user. Each subsequent permission level extends the permissions of the previous level as per the table below:

Level|Permissions
---|---
View|User can view data
Annotate|User can view and annotate data
Import data|User can import, view and annotate data
Copy files|User can copy files, import, view and annotate data
Add files|User can add files, copy files, import, view and annotate data
Modify segmentation|User can modify segmentation, add files, copy files, import, view and annotate data
Delete files|User can delete files, modify segmentation, add files, copy files, import, view and annotate data
Assign user|User can assign additional users, delete files, modify segmentation, add files, copy files, import, view and annotate data


# Set database restore points
[Back to table of contents](#table-of-contents)

Changes are saved to the database as soon as they happen. If you want to be able to revert to a previous state you will want to save database restore points. 

1. Click on _Manage your database_.

2. Select the round checkbox of the database you want to set a restore point for.

3. Click **Quick save** or **Full save** at the bottom of the window to create a restore point. **Quick save** saves label data associated with each unit. **Full save** saves both label data and segmentation start/end points.

***Please note*** that restore points do not affect which songs are in the database or which units are segmented. For example, if you make a save and then delete songs, reverting will not restore the songs to the database. Similarly, if you add songs, reverting will not remove the added songs. In the same way, if you add/delete units, reverting will not remove/restore the segmentation. What reverting _will_ do is restore the label data and (for a full save) the segmentation start/end points for *currently existing* units. If you want to preserve all aspects of a database at a certain point, like a traditional 'Save As', then copy everything to a new database, as described in [Copy songs to another database](#copy-songs-to-another-database) below.  


# Upload songs
[Back to table of contents](#table-of-contents)

If you have already-divided song files on your computer, you can upload these directly. On the navigation pane, click **Upload songs** and select up to 100 WAV files at once to upload. 

 ![](https://i.ibb.co/t8hLv6c/Upload-Songs.png)


For raw recordings that need to be divided into songs, see next step.

# Upload raw recordings and divide into songs
[Back to table of contents](#table-of-contents)

To upload a raw recording and divide it into song selections, do the following: 

On the navigation pane, click *Upload & split raw recording*

1. In the **Upload raw recording** dialogue box, Click **Upload (WAV only)**

2. Select the recording you want to upload

3. Click **Open**

![](https://i.ibb.co/m67XVZS/Upload-Raw1.png)

After selecting a file to upload, an **Upload raw recording** dialogue appears with **Track name** and **Record date** fields. The track name is automatically filled in based on the `wav` filename. For example, `Raw_Recording_001.wav` will by default appear as `Raw_Recording_001`. 

4. Click in the **Track name** field to modify the track name, if you wish. 

5. Click in the **Record date** field to modify the date. By default, the record date is set as the date of recording upload to _Koe_. 

6. Click **Submit track info**.


![](https://i.ibb.co/sW1HrHS/Upload-Raw-Recording-Date-Screen.png)

7. For recordings with more than one channel, select the desired channel. 

8. Play the recording with the playback controls, looking for songs to segment. To play from the beginning, click **Play** button. 

9. You can also play from a specific timepoint by clicking that point, then clicking **Play**. 

With the controls beneath the spectrogram, you can:

10. Adjust spectrogram zoom.

11. Adjust spectrogram colour map. 

12. Adjust playback speed.

13. Adjust spectrogram contrast.

 
![](https://i.ibb.co/TbM0kvF/Split-Raw-Ver2.png)

14. To create a song selection simply drag over the spectrogram to create a selection box. 

![](https://i.ibb.co/zZv1WcG/Click-and-Drag-song-sel.png)

Click the selection box to play it. Adjust the selection box endpoints by holding `Shift` and dragging the box handles that appear.
 
For each selection you make, a row appears in the table beneath. 

15. Fill in annotation columns as desired by double-clicking in those cells.  
 
![](https://i.ibb.co/tbsN2zP/Naming-Scheme-And-Annot.png)

16. You can set an automatic naming scheme for segmented songs. Click the **Naming pattern** box to create a naming scheme with any combination of the following components: `Track name`, `Year`, `Month`, `Day`, `Order`. You can also add custom components to the scheme, such as text strings, if you wish. Click **Rename all** to apply the naming scheme to all existing song selections.

17. Once you’ve finished making song selections, click **Save** to upload the songs to the database. The raw recording will not be saved, only songs – so make sure you finish partitioning all songs in one go.

# Segment songs into units
[Back to table of contents](#table-of-contents)

On the navigation pane, click *View all songs*. You will see your list of songs; click on a song filename to open the song. 
 
![](https://i.ibb.co/fvvjKJ5/Click-a-filename.png)

Much like the previous program view, you can play the song and adjust spectrogram appearance and playback speed. Drag over units on the spectrogram to segment. Mouse over a selection box to highlight that unit’s row in the table. Click a selection box for playback. Fill in annotation columns as desired. Then click **Save segmentation** to save to the database.

***You can return to this view to alter segmentation at any time***.

 
![](https://i.ibb.co/X7S5V6G/Segmentation-view.png)

# Extract unit features
[Back to table of contents](#table-of-contents)

You can extract a wide array of acoustic features from units. These features are used to calculate unit similarity, which is used for constructing ordination and calculating similarity indices. You can also export extracted features as a data matrix (`csv` file).

Go to *Extract features and compare* > *Extract unit features*, then:

1. Select the desired set of features (if in doubt, tick all of them to start with).

2. Select the desired set of aggregation methods (see below for explanation).

3. Type a name for the data matrix (e.g. “All features”). 

4. Click **Submit**. 

 ![](https://i.ibb.co/TczFB5s/Choosing-Feature-Set3.png)

The _Koe_ server will process your request and send a notification email when your extraction job finishes. (Typically this will take only a minute or two). You can see what sets of features you have previously extracted under the Existing data matrices dropdown in this view.

Here are the features offered, with descriptions of each (*coming soon*): 

Feature | Description
--- | ---
spectral flatness|
spectral bandwidth|
spectral centroid|
spectral contrast|
tonnetz|
spectral rolloff|
chroma stft|
chroma cqt|
chroma cens|
mfcc|
zero crossing rate|
total energy|
aggregate entropy|
average entropy|
average power|
max power|
max frequency|
frequency modulation|
amplitude modulation|
goodness of pitch|
amplitude|
normalise|
entropy|
mean frequency|
spectral continuity|
duration|
frame entropy|
average frame power|
max frame power|
dominant frequency|	

Most of these features are frame-based, with the result that units of different lengths are represented by unequal-length feature sequences. It is therefore necessary to aggregate these sequences to arrive at the same dimensional representation for each unit, so that units can be compared.
Aggregation methods offered:

Aggregation method | Description
--- | ---
Mean|
Median|
Standard Deviation|
Divcon_3_mean|
Divcon_5_mean|
Divcon_7_mean|	

To export extracted feature matrices as `csv` for external use, click **Download**. 

***If your dataset is very big, you will need a lot of free RAM for this to work. For example, with 21k units, you will need at least 8 GB of free RAM***.

# Construct ordination
[Back to table of contents](#table-of-contents)

_Koe_ can produce interactive two- or three-dimensional ordination plots, based on the unit features extracted in the previous step. Notably, two-dimensional plots can be used to classify units directly on the plot, which greatly expedites the classification process (see next section). To construct an ordination, go to **Extract features and compare > Construct ordination** and choose a data matrix from the Existing data matrices dropdown list (1). 

![](https://i.ibb.co/9yYhTSD/Construct-Ordination3.png)

Choose an ordination method (2): **PCA** (Principal Components Analysis), **ICA** (Independent Component Analysis), **MDS** (Multi-Dimensional Scaling) or **t-SNE** (t-distributed Stochastic Neighbor Embedding) with PCA prepocessing. Since t-SNE preserves local structure in the data, it is particularly effective for defining and discriminating between different clusters.
Choose (3) the desired number of dimensions: two or three. Then click **Submit** (4). The _Koe_ server will process your request and send a notification email when your ordination construction job finishes. (Typically this will take only a few minutes). 

# View interactive ordination and classify units
[Back to table of contents](#table-of-contents)

Click **Classify & manage units > Ordination**. If you have constructed several ordinations, choose the one you want from the Current ordination dropdown list in the active view controls on the side bar.
For 2D ordinations, a plot will be generated like the below. 

![](https://i.ibb.co/mcyXYNb/Ordination-view.png)

The plot is controlled by a toolbar at the top left of the plot:

 
![](https://i.ibb.co/Kh7MqC6/Plot-buttons.png)

With the lasso tool (selected by default), encircle groups of points on the plot to see their spectrograms. Mousing over a point in a selection highlights the corresponding spectrogram in the left-hand panel. Click a point on the plot or its spectrogram for audio.

Classify selections in bulk by clicking **Label** beneath the spectrograms pane. You can label at up to three levels of granularity. 
 

![](https://i.ibb.co/QXn4y1b/Label-button-in-ordination-view.png)


As you add more classes, they each acquire a distinctive point type. Toggle class visibility by clicking the legend, zoom the plot (with the zoom tool) for more refined detail.

You can also view selections as an interactive unit table by clicking **View table**. More information on the unit table below.

# Calculate similarity
[Back to table of contents](#table-of-contents)

A second method for expediting classification is to use unit similarity indices. In the unit table (below) the similarity index is used to sort your units by spectral similarity, assisting rapid manual classification by grouping syllables in clusters that can be labelled in bulk.

You have two input options for calculating a similarity index: one is to use an extracted feature set, and the other is to use the coordinates of a constructed ordination. Go to **Extract features and compare > Calculate similarity** and select an option from Existing data matrices (for the former option) or Existing ordinations (for the latter).  For optimal results we recommend using an existing t-SNE ordination as the input for the similarity index. Then click **Submit**. The _Koe_ server will process your request and send a notification email when your similarity calculation job finishes. (Typically this will take only a few minutes). 

# View interactive unit table and classify units
[Back to table of contents](#table-of-contents)

Click on **Classify & manage units > Unit table** to see all your units as an interactive unit table. 

 
![](https://i.ibb.co/wWpzWN6/Unit-Table-1.png)

Much like in *Excel*, you can click on a cell to select it, or move around the grid with the arrow keys. `Page Up` and `Page Down` will page through one screen-height at a time. To hear a syllable, simply click on its spectrogram, or press `spacebar` with spectrogram cell selected. There is a speed slider at the top of the sidebar for slowing down playback; this helps our human ears hear details not apparent at full speed. Single-click on a cell to select cell contents (e.g. to copy to the clipboard), or double-click on a cell to alter cell content, if it is editable (editable cells contain a pencil icon).

Unit table columns (re-order columns simply by dragging their headers):

Column name|Description
---|---
ID|Unique syllable ID
Start|Start time of the syllable (milliseconds from song start).
End|End time of the syllable (milliseconds from song start).
Duration|Duration of the syllable (in milliseconds)
Individual|The ID of the vocalising individual
Song|Name of the song file the syllable comes from
Checkbox|This is the column you will use for selecting rows.
Spectrogram|Shows a spectrogram of the raw signal. Click to hear audio.
Label columns (Label, Subfamily, Family)|These are where you label your units. There are three independent columns for different levels of label granularity. Label is for the most fine-scale labelling, Subfamily is broader, and Family is the broadest.
Sex|The sex of the vocalising individual
Quality|The quality of the song. For example, you could use EX = Excellent, VG = Very Good, G = Good, OK = Ok, B = Bad.
Similarity Index|Sort by this column to group syllables by acoustic similarity (provided you have calculated similarity index as above).
Note|Write notes about a row
Date|The date of the raw recording

## Sorting by columns
[Back to table of contents](#table-of-contents)

Sort by a column by clicking on its header (e.g. **Duration**). To sort by multiple columns at once, `Shift+click` subsequent headers.

## Classifying
[Back to table of contents](#table-of-contents)

Select multiple rows of the same type by clicking their checkboxes or pressing spacebar with the checkbox cell selected. When you have finished selecting rows, press `Ctrl+Shift+L` to bulk label all selected rows at the fine-scale level. `Ctrl+Shift+F` bulk labels at the broad-scale “Family” level, and `Ctrl+Shift+S` bulk labels at the intermediate “Subfamily” level. 

Alternatively, click the menu button on the right-hand side of the **Label**, **Subfamily** or **Family** column header and select **Bulk set value**:

![](https://i.ibb.co/X4Mb8SV/Set-Label2.png)
A dialogue box will appear:

![](https://i.ibb.co/6rRVYxX/SetLabel.png)

If you are creating a new class, type any new name you like. If you are adding a group of units to a pre-existing class, then start typing the name of the class and it will appear in the dropdown list. The numbers beside each label class in the dropdown list indicate how many instances of that class there are in the dataset. Click the correct class name on the list, then click Set. All selected rows will now have this label.

Note that after labelling, all selected rows will remain selected. You can un-select all rows quickly with `Ctrl`+`

You can also classify an individual unit by double-clicking the label, subfamily or family cell and typing a string. If the label class already exists you will see it in the dropdown list. Click the list item you want, or use `Alt+Down` to navigate down the list and `Enter` to select:

![](https://i.ibb.co/1LGTDdZ/Double-click-cell-to-name.png)

# Exemplars
[Back to table of contents](#table-of-contents)

Every new label class you create gets automatically added to the **Exemplars** view, which functions as a class catalogue to reference during classification. This view has one row per type, with up to 10 randomly-selected exemplars for each row. Go to **Classify & manage units > Exemplars** to see your exemplars. Click on spectrograms to play the sound, and change playback speed with the speed slider, just as in other views. Click **Next 10 random exemplars** to randomly select the next batch. 
 
![](https://i.ibb.co/gTPWXNQ/exemplars-3.png)

You can have _Koe_ open in as many tabs or windows as you want, so it’s easy to have exemplars in one tab and unit table in another, to help you label by comparison. If you make changes in one tab, refresh your other tabs to see the changes.

# Filtering
[Back to table of contents](#table-of-contents)

The filter box at the top of each program view is a quick and powerful way to filter your data. It takes regular expressions (see https://www.computerhope.com/jargon/r/regex.htm for a crash course on using regex), but it can also be used simply with no technical expertise. Simply mouse over a column header, click the dropdown arrow that appears, and select **Filter**. 

![](https://i.ibb.co/mhG32KG/Using-the-filter.png)

Then type the string you want to filter by. For example, in the unit table, to filter rows with a certain label, click the **Label** column dropdown and click **Filter**, then type a string, e.g.

`label: crazysqueak`

You can also filter by multiple columns at once, separated by semicolons.
`label: crazysqueak; song: BobtheBat_1.wav`

To filter numerical columns, such as ID, use `==` for 'exactly', `>` and `<` for 'greater than' and 'less than', respectively. 

`^` indicates the start of a string, and `$` indicates the end; for example, 
`label: squeak` 
will return rows with ‘squeak’ anywhere in the label, such as ‘crazysqueak’, ‘squeaky’, ‘upsqueak’.

`label: ^squeak`
will return rows beginning  with ‘squeak’, such as ‘squeaky’.

`label: squeak$`
will return rows ending  with ‘squeak’, such as ‘crazysqueak’, ‘upsqueak’.

`label: ^squeak$`
will return rows with exactly ‘squeak’ (nothing before or after).

`label: ^$`
is a handy way of finding rows with blank labels.

# View all songs
[Back to table of contents](#table-of-contents)

Click on **View all songs**. Here you can see all your songs, with one row per song. You will see the song sequence structure as a sequence of unit labels.

To illustrate, the figure below shows a song (upper panel) and how it is represented in **View all songs** as a string of labels (lower panel). 
 
![](https://i.ibb.co/DCp3vCg/Songs-view.png)
Click on a unit to play it and see its spectrogram:
  
![](https://i.ibb.co/QkDJnqk/Songs-view-click-on-unit.png)

Click the play button at the start of a sequence to play the entire song. Use the filter to search for songs of a particular unit sequence, e.g.
`sequence:"trill"-"dragon"`
will filter for all songs with a `trill` unit immediately followed by a `dragon` unit. This is useful for finding songs with a shared pattern and exploring syntax.

# Mine sequence structure
[Back to table of contents](#table-of-contents)

As one way of exploring rules that may govern song structure (i.e. syntax), _Koe_ uses the cSPADE (constrained Sequential Pattern Discovery using Equivalence classes) algorithm ([Zaki, 2001](https://link.springer.com/article/10.1023/A:1007652502315)) to discover commonly-occurring sequences in a set of songs.

Following  [Zaki (2001)](https://link.springer.com/article/10.1023/A:1007652502315),  we  consider a sequence, [α] to be an ordered list of q acoustic units denoted as [(α1)(α2)...(αq)]. A sequence rule is written [A] ⇒ [B] (i.e. sequence A ‘implies’ sequence B, where [B] is a supersequence of [A]).   _Koe_’s implementation of cSPADE  considers only the next unit when considering potential patterns in the sequence (i.e. [B] is constrained to be one unit longer than [A]).

![](https://i.ibb.co/6DHTNNv/c-SPADE-table.png)

Credible rules have a large *confidence factor*, a large level of *support* and a value of *lift* greater than one (as defined below).

**Support**: The level of support is how often the supersequence [B] occurs in the database (specifically, how many songs contain the supersequence at least once).

**Confidence**: The strength of an association is defined by its confidence factor (hereafter ‘confidence’), which is the percentage of songs in which [B] occurs given that [A] has occurred.

**Lift**: Lift measures the ability of the rule when predicting [B] relative to chance (specifically how many times more songs contain the sequence than expected by chance).  It is equal to the confidence of the rule, divided by the proportion of songs containing [B].

To demonstrate cSPADE, consider the ten songs shown in the figure below to be a population of songs.  

![](https://i.ibb.co/5xJ6y8C/Half-of-Song-View.png)
 
The rule 

[(`Stutter`)(`Waah(magpie)`)] ⇒ [(`Stutter`)(`Waah(magpie)`)(`Pipe(B6)`)]

has a *support* of 0.4 since the supersequence occurs in four of the 10 songs. The rule has a *confidence* of 0.8, because in four of the five songs that contain [(`Stutter`)(`Waah(magpie)`)] the transition to (`Pipe(B6)`) occurs.  The proportion of songs with (`Pipe(B6)`) is 0.6, so the *lift* of this rule is 1.33. That is, while 60% of the 10 songs contain (`Pipe(B6)`), 80% of those songs with [(`Stutter`)(`Waah(magpie)`)] are directly followed by (`Pipe(B6)`).

# Visualise sequence structure as a network
[Back to table of contents](#table-of-contents)

![](https://i.ibb.co/QpyGwQj/c-SPADEand-Network-1.png)

Two-unit associations from cSPADE can be visualised using a directed network. The network models the direction and strength of association between pairs of units, across a population of songs. Units are represented by nodes (vertices) which are joined by lines (edges) if the units occur consecutively (by default _Koe_ shows only those sequences that occur in at least 1% of songs).  The order of units is indicated by arrow direction, and strength of association between units (lift) is represented by edge thickness. Visually cluttered networks can be simplified using the filter, e.g. to show only associations with high lift.

Control network appearance with the following controls:

Network control | Description
--- | ---
Separate units by actual time (on/off)|
  *Max gap* (10ms-1000ms)|The maximum gap length between units before they are no longer considered to be in the same sequence
  *Min gap* (1ms-100ms)|The minimum gap length between units below which they are no longer considered to be in the same sequence
Show pseudo begin and end (on/off)| Displays start and end nodes, to visualise which classes tend to start and/or end songs 
Show node labels (on/off)| Toggle visibility of node labels
Reactive pseudo start (on/off)| Pulls starting units towards the start node
Reactive pseudo end (on/off)| Pulls ending units towards the end node
Centering (on/off)| Prevents the network clumping in a corner of the screen
Repulsion (1-50)| Determines the extent to which nodes actively repel each other
Distance (10%-400%)| Determines how ‘spread out’ the nodes are

Nodes can also be dragged around with the mouse to optimise network appearance.

# Exporting your data
[Back to table of contents](#table-of-contents)

You can export the data from each view as a CSV file by clicking **Export entire table (csv)** or **Export filtered subset (csv)** on the active controls pane.

# Copy songs to another database
[Back to table of contents](#table-of-contents)

First make sure you have created the database which you want to copy songs to. Then, under **View all songs**, select the songs you want to copy (1), and click **Copy to another database** (2). Type the name of the database to copy to (3) then click **Yes** (4)

![](https://i.ibb.co/Lz1Ltz2/Copy-Songs-to-new-database.png)

# Make database subsets (collections)
[Back to table of contents](#table-of-contents)

You can make collections of units as convenient subsets for running through analyses. Under **Classify & manage units > Unit table**, select all the units you want to be in the collection, then click **Make a Collection from selected units** on the active controls pane. Type a name for the collection, then click **Set**. Note that a Collection is not separate from the parent database – any changes you make to the Collection will be reflected in the parent database. Therefore you should take care when naming the collection so that you will remember which parent it belongs to.
 
If you want to create a subset that you can modify independently from the parent database, go to **View all songs** and copy songs to another database. Then you can edit freely without affecting the original database. To achieve this, do the following:

1. [Create a new database](#create-a-new-database) under _Manage your database_.

2. Go to _View all songs_.

3. Under the **Current database** dropdown list on the controls pane, choose the database you want to copy songs *from*.

4. Select the songs you want to copy by checking their checkboxes.

5. Click **Copy to another database** on the active controls pane.

6. Type the name of the newly created database you want to copy songs *to*.

7. Click **copy**



# Analysis Tutorial: Case Study of NZ bellbird song

[Back to table of contents](#table-of-contents)


![](https://i.ibb.co/ZNT7vyJ/Bellbirds-On-Stick.jpg)
										**NZ bellbird (_Anthornis melanura_) male (front) and female (back)**.

Here we give a detailed walk-through tutorial of the analyses performed in Fukuzawa et al. (2019) [URL OF PAPER HERE]. 

### Getting started

To follow along in *Koe* with the same dataset:

1. Click [here](https://drive.google.com/open?id=1hiYB_-ZUsgZ4FeQVFGWm0WciqUtBFYPm) to download a zip file of database labels. 

2. Go to _Koe_ ([https://koe.io.ac.nz](https://koe.io.ac.nz)).

3. Sign in (if you aren't already).

4. Navigate to _Manage your database_. 

5. Select the **Bellbirds_Case_Study** database from the **Database** panel by clicking the round checkbox next to its name.
 
7. Click **Load ZIP** beneath the **Saved versions** panel.

8. Locate the zip file you downloaded in step 1. 

9. Click **Open**.

![](https://i.ibb.co/r7L9y3J/Loading-Label-Zip.png)


You have now loaded the label data for the units in the database and will be able to see unit labels.

***Please note: by accessing the datasets in this tutorial you agree not to use the data in any form of publication, except by express consent of the authors Wesley Webb and Yukio Fukuzawa.***



### Trying out the filter

1. Navigate to _Unit table_ view (_Classify & manage units_ > _Unit table_) 

2. Make sure that the current database is **Bellbirds_Case_Study**; select it from the **Current database** dropdown on the navigation pane if not.

Data can be explored quickly using Koe's filter, which can combine different criteria specified by a regular expression. For example, `duration:<100; sex:F; label:Downsqueak` returns only units with duration shorter than 100ms, vocalised by female birds, and label containing *Downsqueak*. Try it:

![](https://i.ibb.co/JKzvjgp/Case-Study-Filter-Before.png)
![](https://i.ibb.co/rwn7zBW/Grey-Down-Arrow.png)
![](https://i.ibb.co/RSTk3GC/Case-Study-Filter-After.png)

**Below, we use the filter to compare male and female unit diversity across the whole metapopulation, then between males at two sites.** 

## What is the overall unit diversity for male and female bellbirds across all seven sites? 

[Back to table of contents](#table-of-contents)

### Find the total number of classes

*Exemplars* view (*Classify & manage units* > *Exemplars*) displays the catalogue of unit classes, with a count of classes top left (where the arrow is pointing). This reveals **754** fine-scale classes in total: 

![](https://i.ibb.co/4JD2zm1/Case-Study-Diversity1.png)

**Now we want to see how many of the 754 are sung by males, how many by females, and how many are shared between the sexes.**

### Make a database subset for males

Make subset 'collections' by sex as follows:

1. Go to *Classify & manage units* > *Unit table* 

![](https://i.ibb.co/fXjGTrj/Case-Study-Diversity-MFSubset-1-2.png)

 
2. Type `sex:M` in the filter box to filter for all units sung by males
 
3. Select the checkbox header to select all filtered rows.

![](https://i.ibb.co/9N3nHgL/Case-Study-Diversity-MFSubset-2-2.png)

4.  Click **Make a Collection from selected units** on the active controls pane. 

![](https://i.ibb.co/QDPfky8/Case-Study-Diversity-MFSubset-3.png)

5. Type a name for the collection (e.g. "Bellbirds_Males") 

![](https://i.ibb.co/X4sndkh/Case-Study-Diversity-MFSubset-4.png)

6. Click **Set**.

7. **Deselect** the selected rows by clicking the checkbox header or typing `ctrl`+*`*.

### Make a database subset for females

Make a subset for units sung by *females* in exactly the same way: 

1. Replace the filter with`sex:F` to filter for all units sung by females.
 
2. Select the checkbox header to select all filtered rows.

3. Click **Make a Collection from selected units**

4. Type a name for the collection (e.g. "Bellbirds_Females")

5. Click **Set**.

6. **Deselect** the selected rows by clicking the checkbox header or typing `ctrl`+*`*.


### Find how many classes are sung by males

Go back to *Exemplars* view (_Classify & manage units_>_Exemplars_). 

1. Click on the **Current database** dropdown in the active controls pane. 

2. Select the male subset Collection you made. 

The class count at the top left (where the arrow is pointing) shows there are **517** fine-scale classes for males:

![](https://i.ibb.co/nQLTxNS/Case-Study-Diversity-All-Mal.png)


### Find how many classes are sung by females
Repeat the process for the female subset. The class count shows there are **415** fine-scale classes for females:

![](https://i.ibb.co/71kmqch/Case-Study-Diversity-All-Fem.png)

### Calculating repertoire overlap

If there are **754** fine-scale classes overall, with **517** sung by males and **415** sung by females, there must be **178** (24%) sung by both (517 + 415 – 754 = 178).

Here's another slightly more involved question:

## How many male unit types are now shared between Tawharanui and source population Hauturu?
[Back to table of contents](#table-of-contents)

![](https://i.ibb.co/KsVqhL2/LBI-TAW-Headerimage.png)

In 2005, bellbirds from Hauturu (also known as Little Barrier Island; **LBI**) naturally recolonized Tawharanui Peninsula (**TAW**) following pest control. At that point, repertoires of source and founder populations were indistinguishable (Brunton et al., 2008). After a decade of potential cultural divergence, it is of interest to assess the **current degree of repertoire overlap between the sites**.

We will do this for males.

**Note:** All our songs have filenames that start with a three-character site name (`LBI` and `TAW` in this case) followed by an `_`. We use this feature to filter for songs from different sites.

### Make a subset for males on LBI
First we will go to *Unit table* view (_Classify & manage units_ > _Unit table_) and make a 'collection' containing units sung by males from LBI:

1. Type `sex:M; song:LBI_` in the filter.

2. In the resulting unit table, select all rows by clicking the checkbox header.

3. Click **Make a Collection from selected units** on the controls pane.


![](https://i.ibb.co/Rv6fk4W/Filtering-Making-Collections-LBI.png)


4. Name the collection something logical (e.g. "LBI_M") and click **Set**.
![](https://i.ibb.co/hCGJ47q/Name-Collection1.png)

5. Deselect all rows by unchecking the checkbox header, or pressing `Ctrl`+*`*


### Make a subset for males on TAW

1. Replace the filter with `sex:M; song:TAW_`

2. In the resulting unit table, select all rows by clicking the checkbox header

3. Click **Make a Collection from selected units** on the controls pane

![](https://i.ibb.co/c24y9Cg/Filtering-Making-Collections-TAW.png)

4. Name the collection something logical (e.g. "TAW_M") and click **Set**
![](https://i.ibb.co/5L0Mfcc/Name-Collection2.png)

5. Deselect all rows by unchecking the checkbox header, or pressing `Ctrl`+*`*.

### Find repertoire size for males on LBI

To find the repertoire size of the male LBI collection, go to *Exemplars* view (*Classify & manage units* > *Exemplars*):

1. Click on the current database dropdown.

2. Select your collection for LBI males, whatever you named it.

3. In the top left (where the arrow is pointing) is the count of class types in the collection. In this case, **141** male fine-scale unit classes on LBI:

![](https://i.ibb.co/dtNQL6K/Case-Study-Diversity-LBI-M.png)


4. Export the *Exemplars* view data as a `.csv` file. Click **Export entire table (csv)** on the active controls pane.

![](https://i.ibb.co/mNRnGfq/Export-Entire-Table-with-Clickerhand.png)



### Find repertoire size for males on TAW

Open the Tawharanui (TAW) male collection in *Exemplars* view (*Classify & manage units > Exemplars*) exactly as previous:

1. Click on the **Current database** dropdown

2. Select your collection for TAW males, whatever you named it

3. In this case we find 104 male fine-scale unit classes on TAW:

![](https://i.ibb.co/fpNMZ75/Case-Study-Diversity-TAW-M.png)


4. Export this *Exemplars* view data, too. Click **Export entire table (csv)** on the active controls pane.

![](https://i.ibb.co/mNRnGfq/Export-Entire-Table-with-Clickerhand.png)

### Calculate LBI-TAW repertoire overlap

The two downloaded `.csv` files will be in the downloads bar at the bottom of your browser. (You can also find them in your Downloads folder on your computer).

![](https://i.ibb.co/XFcD1PH/Downloaded-CSVs-Bottom.png)

The files contain two columns: (1) the list of classes present in the collection, and (2) the counts of those classes.

![](https://i.ibb.co/5xyF97w/Two-Lists-Side-By-Side.png)

There are several ways to find the classes shared between the two lists. You could do it in _Excel_ with formulas. Here we will read the two lists into _R_ and use `intersect` to find the classes common to both lists.

1. Read in the LBI and TAW csv files (*Note*: replace filepaths with your own), and store them as objects `LBI_Males` and `TAW_Males`:

```

LBI_Males <- read.csv("C:/Downloads/koe-exemplars-2019-03-07_15-26-57.csv",header=TRUE)

TAW_Males <- read.csv("C:/Downloads/koe-exemplars-2019-03-07_15-27-07.csv",header=TRUE)

```

2. Now we find the the classes that are common to both files. We are only interested in the first column (the list of classes) from each file; hence the `[,1]` in the code which extracts the first column: 

```

Shared_classes <- intersect(LBI_Males[,1], TAW_Males[,1])

```

3. The list of shared classes is now stored in the object `Shared_classes`, which looks like this:

```
> Shared_classes
 [1] "Chump"                           "Click"                          
 [3] "Cough(clickhigh)"                "Cough(short)"                   
 [5] "Down(slightcurve+click)"         "Downsqueak(chumpbit)_Pipe(high)"
 [7] "Ghh_Chump"                       "Pipe(A#[6])"                    
 [9] "Pipe(A#[6]+)"                    "Pipe(A#[6]bent)"                
[11] "Pipe(A[6])"                      "Pipe(A[6]+)"                    
[13] "Pipe(B[6])"                      "Pipe(B[6]+)"                    
[15] "Pipe(C[7])"                      "Pipe(D#[6])"                    
[17] "Pipe(D#[6]+)"                    "Pipe(D[6])"                     
[19] "Pipe(D[6]+)"                     "Pipe(D[6]bent)"                 
[21] "Pipe(D[7])"                      "Pipe(E[6])"                     
[23] "Pipe(F#[6])"                     "Pipe(F#[6]+)"                   
[25] "Pipe(F#[7]+)"                    "Pipe(G#[6]+)"                   
[27] "Pipe(G[6])"                      "Pipe(G[6]+)"                    
[29] "Pipe_Upslope_Pipe"               "Stutter"                        
[31] "Stutter_Stutter(LBITAW+nownow)"  "Stutter_Stutter_Stutter"        
[33] "Tink"                            "UNKNOWN"                        
[35] "Upsqueak(cleanglass)"           

```

There are 35 Tawharanui male unit classes shared with Hauturu (**34%** of the male Tawharanui population repertoire; 35/104 = 34%).

In other words, since colonization **66%** of the unit classes sung by males at Tawharanui appear to have been innovated.


## Evaluating song structure in bellbirds
[Back to table of contents](#table-of-contents)

![](https://i.ibb.co/Z6rPBMF/Network-Headerimage.png)

To help you analyse sequence structure in detail, _Mine sequence structure_ view shows the strength of association between unit classes using the cSPADE algorithm (Zaki, 2001), and produces network visualisations. 

**Here we will use _Mine sequence structure_ to compare the sequence structure of male and female bellbird song on Tiritiri Matangi Island (TMI).** 

First, [exactly as in previous sections](#what-is-the-overall-unit-diversity-for-male-and-female-bellbirds-across-all-seven-sites), we need to make collections (database subsets) for males and females on TMI. 

### Make a subset collection for *males* on TMI:

1. Go to *Unit table* view (_Classify & manage units_ > _Unit table_)

2. Type `sex:M; song:TMI_` in the filter
 
3. In the resulting unit table, select all rows by clicking the checkbox header
 
4. Click **Make a Collection from selected units** on the controls pane
 
5. Name the collection something logical and click **Set**

6. Deselect all rows by unchecking the checkbox header, or pressing `Ctrl`+*`*



### Make a subset collection for *females* on TMI:

1. Replace the filter with `sex:F; song:TMI_`

2. In the resulting unit table, select all rows by clicking the checkbox header

3. Click **Make a Collection from selected units** on the controls pane

4. Name the collection something logical and click **Set**

5. Deselect all rows by unchecking the checkbox header, or pressing `Ctrl`+*`*



### Produce cSPADE table and network for *males* on TMI:

1. Click on _Mine sequence structure_ in the navigation pane. 

![](https://i.ibb.co/vmkmD3m/Mine-Sequence-Structure-Button.png)



2. Click on the **Current database** dropdown.

3. Select your collection for TMI males, whatever you named it.

![](https://i.ibb.co/4dyMJsZ/Case-Study-TMISequence2.png)



You will see a table of class associations on the left, and a network visualisation on the right.

![](https://i.ibb.co/QpyGwQj/c-SPADEand-Network-1.png)

The cSPADE output table enumerates the strength of association for sequences of units. For details of the cSPADE algorithm see [this previous section](#insert-proper-hyperlink).

The interactive network visualisation shows all the 2-unit associations from the cSPADE table. The network models the direction and strength of association between pairs of units, across a population of songs (in this case, the population consists of males on TMI). 

Units are represented by nodes (the circles) which are joined by lines (edges) if the units occur _consecutively_ within songs.   The order of units is indicated by arrow direction, and strength of association between units (_lift_) is represented by edge thickness. 





Again, see [this section](#) to be reminded of definitions and [this section](#) on adjusting network appearance.

By default the network shows only those sequences that occur in at least 1% of songs. In this case, there are a high number of associations, leading to a cluttered network. We will increase the threshold to visualise only those associations that occur in **more than 5%** of songs.

4. Type `support:>0.05` in the filter box and observe how the network is now much simpler:

![](https://i.ibb.co/LpS2fYh/Case-Study-Filtering-MNetwork.png)

5. Export the filtered subset of the cSPADE table by clicking **Export filtered subset (csv)** in the active controls pane:

![](https://i.ibb.co/dfYWrTM/Export-Filtered-Subset.png)





### Produce cSPADE table and network for *females* on TMI:

We want to compare networks for males and females side-by-side, so let's duplicate the current _Koe_ browser tab to preserve the male network before we create the female network. 

1. Right-click the tab then click **Duplicate** from the dropdown menu (the menu will look different in different browsers). 

![](https://i.ibb.co/bRVC4qn/Duplicate-Seq-Mining-Tab.png)

2. If you are using two computer monitors, drag the new tab to the second monitor, so that you can see both simultaneously. One tab will be for the male network (already produced) and the other for the female network.

3. On the tab you want to produce the female network, click on the **Current database** dropdown.

4. Select your collection for TMI females, whatever you named it.

Similarly to the male network, at the default threshold of 1% occurrence (present in at least 1% of songs), the network is cluttered with many associations: 
![](https://i.ibb.co/MRNhKmN/c-SPADEand-Network-Fem.png)

To be comparable with the male network, we will increase the threshold to visualise only those associations that occur in **more than 5%** of songs.

5. Type `support:>0.05` in the filter box

![](https://i.ibb.co/2MqXCrg/Case-Study-Filtering-FNetwork.png)

6. Export the filtered subset of the cSPADE table by clicking **Export filtered subset (csv)** in the active controls pane:

![](https://i.ibb.co/dfYWrTM/Export-Filtered-Subset.png)

### Compare male and female networks

![](https://i.ibb.co/wBQNBSc/Male-Female-Network.png)


At this threshold, the songs of both sexes contain some nodes with many connections; these unit classes (e.g. _Dragon_ in males, _Stutter_ in females) can be preceded/followed by many different classes. 

Both sexes also contain nodes which are strictly preceded/followed by a certain class; for example, in males _Waah(mid+low)_ is always followed by _Dragon_, and in females _Peakwhistle(TMI)_ is always preceded by _Chiup_.  

We can see that both sexes sing repeated units, represented by looped lines: 

**For males**: _Dragon_, _Stutter_, _Cough(TMI+click)_ 
**For females**: _Stutter_, _Stutter(wavey)_, _Pipe(D#[7]+)_, _Pipe(E[7])_ 

A notable difference in the female network is this chain of strongly connected nodes, upper left-hand-side of the graph: 

`Killem` → `Pipe(C#[7]+)` → `Upsqueak_Flatsqueak(1)` → `Downsqueak(twopart)` → `Down_Click_Stepdown` → `Stepdown(C[7]-C[6])`.

The thick lines between these pairs of classes on the graph indicate high values of _lift_; that is, each two-unit association occurs much more often than would be expected by chance. Note this does not necessarily imply that the entire chain occurs in any one song, but rather that each consecutive pair is strongly associated.

### Explore male cSPADE table

1. Find the male cSPADE table `csv` file you previously exported. It will be in your computer's Downloads folder.

2. Open it in *Excel*

3. Sort the table by the **chainlength** column from lowest to highest, then secondarily by the **support** column from highest to lowest:

![](https://i.ibb.co/YWzM8jN/Sort-Excel.png)


The sorted data should look like this:

![](https://i.ibb.co/TWKWYg4/Malec-SPADEin-Excel-1.png)


These associations at the top of the table (with chain length of 1) are not true associations *per se*, as they are only one unit long. They give useful information about how the number and proportion of songs those unit classes occur in (transcount and support columns, respectively). However, confidence and lift values cannot be calculated because these require associations with two or more units (hence the nonsensical **-1** values in these columns). 

`__PSEUDO_START__` and `__PSEUDO_END__` are not true classes, but mark the start and end points of the song. As every song has a start and end, both have a support of **1** (meaning they occur in 100% of songs).

The third row of the table shows that `Dragon` occurs in 201 songs (transcount column), which is 51.7% of all the songs in the male TMI population (support column). By this measure it is the most prevalent male syllable class on TMI; next most prevalent are `Cough(TMI+click)` (40.1% of songs), `Downsqueak(hook)` (34.7% of songs), and so on down the list.

3. Scroll down or filter the table to find associations with a chain length of 2. These are the associations visualised in the network diagram.

![](https://i.ibb.co/Twdpk0X/Malec-SPADEin-Excel-2.png)


The sequence: 

`Cough(TMI+click)` ⇒ `Downsqueak(hook)`

has a **support** of 0.32, which means this sequence occurs in 32% of songs. 

It has a **confidence** of 0.81, which means that when `Cough(TMI+click)` occurs, `Downsqueak(hook)` comes next in 81% of songs. 

It has a **lift** of 2.33, which means that `Downsqueak(hook)` follows `Cough(TMI+click)` in 2.33 times the number of songs as expected by chance.

**Note**: In the notation of Zaki (2001) this association would be written
[(`Cough(TMI+click)`)]⇒[(`Cough(TMI+click)`)(`Downsqueak(hook)`)]


***Male song tends to start with one of four syllable types***

By looking at two-unit associations beginning with `__PSEUDO_START__`, we can see which syllables tend to occur at the start of male songs:

The 'sequence'

`__PSEUDO_START__` ⇒ `Stutter` 

has a **support** of 0.29, which means that in 29% of songs in this male population, `__PSEUDO_START__` ⇒ `Stutter` occurs (that is, `Stutter` is the starting syllable).

It also has a **confidence** of 0.29, which means given `__PSEUDO_START__`, `Stutter` follows in 29% of songs (in this case, this means the same as support).

It has a **lift** of 0.95, which means that `Stutter` follows `__PSEUDO_START__` in 95% as many songs as expected by chance, based on the frequency of `Stutter` in the dataset.

The other three starting syllables are: 

`__PSEUDO_START__` ⇒ `Cough(TMI+click)` (support=0.23, confidence=0.23, lift=0.57)

`__PSEUDO_START__` ⇒ `Downsqueak(bitunder)_Pipe(low)` (support=0.10, confidence=0.10, lift=0.45)

`__PSEUDO_START__` ⇒ ` Waah(rough)` (support=0.08, confidence=0.08, lift=0.30)


***Three syllable types tend to end male song***

By looking at two-unit associations ending with `__PSEUDO_END__`, we can see which syllables tend to occur at the end of male songs:

`Moustache` ⇒ `__PSEUDO_END__` (support=0.12, confidence=0.81, lift=0.81)

`Dragon` ⇒ `__PSEUDO_END__` (support=0.30, confidence=0.57, lift=0.57)

`Cough(TMI+click)` ⇒ `__PSEUDO_END__` (support=0.12, confidence=0.29, lift=0.29)

4. Scroll down the table to find associations with a chain length of 3.

![](https://i.ibb.co/P9XNV13/Malec-SPADEin-Excel-3.png)

The sequence: 

`Trill ⇒ Dragon` ⇒ `Moustache`

has a **support** of 0.08, which means this sequence occurs in 8% of songs. 

It has a **confidence** of 0.86, which means that when `Trill ⇒ Dragon` occurs, `Moustache` comes next in 86% of songs. 

It has a **lift** of 5.9, which means that `Moustache` follows `Trill ⇒ Dragon` in 5.9 times the number of songs as expected by chance.

**Note**: In the notation of Zaki (2001) this association would be written
[(`Trill`)(`Dragon`)]⇒[(`Trill`)(`Dragon`)(`Moustache`)]



### Explore female cSPADE table

1. Find the female cSPADE table `csv` file you previously exported. It will be in your computer's Downloads folder.

2. Open it in *Excel*

3. Sort the table by the **chainlength** column from lowest to highest, then secondarily by the **support** column from highest to lowest:

![](https://i.ibb.co/YWzM8jN/Sort-Excel.png)


The sorted data should look like this:

![](https://i.ibb.co/Y0Rj4Qv/Femalec-SPADEin-Excel-1.png)

The third row of the table shows that `Stutter` occurs in 129 songs (transcount column), which is 93.4% of all the songs in the female TMI population (support column). By this measure it is the most prevalent female syllable class on TMI (compared to 51.7% for the most prevalent class in males).

The next most prevalent female classes are `Chiup` (59.4% of songs), `Downcurve(doublevoiced)` (36.2% of songs), and so on down the list.

3. Scroll down to find associations with a chain length of 2. These are the associations visualised in the network diagram.

![](https://i.ibb.co/yyKCWr8/Femalec-SPADEin-Excel-2.png)

Here we can see the importance of `Stutter` syllable types for the structure of female bellbird song.

***Stutter almost always starts female songs***

`__PSEUDO_START__` ⇒ `Stutter`

has a **support** of 0.91, which means that in 91% of songs in this population, `Stutter` is the starting syllable.

It also has a **confidence** of 0.91, which means given the start of a song (`__PSEUDO_START__`), `Stutter` follows in 91% of cases.

It has a **lift** of 0.97, which means that `Stutter` follows `__PSEUDO_START__` 97% as often as expected by chance.




***Stutter tends to repeat in female songs***

`Stutter` ⇒ `Stutter` is common (support=0.85, confidence=0.91, lift=0.97).

In fact, if we scroll down the table we see that `Stutter` is commonly repeated many times:

![](https://i.ibb.co/9whfNJ9/Femalec-SPADEin-Excel-3.png)

For example, 

`Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter` ⇒ `Stutter` 

occurs in 29% of songs

`Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter ⇒ Stutter` ⇒ `Stutter`

occurs in 15% of songs.


***Stutter sometimes ends female songs***

`Stutter` ⇒ `__PSUEDO_END__` occurs in 38% of songs (support=0.38, confidence=0.40, lift=0.40).


## Tutorial conclusions
[Back to table of contents](#table-of-contents)

These examples have illustrated a some simple ways to assess unit repertoire size and repertoire sharing, and demonstrated how to examine sequence structure using the cSPADE algorithm and network visualisations. Data exported from _Koe_ enable many more kinds of analyses in other software. 

For example:

* *EstimateS* ([http://viceroy.eeb.uconn.edu/estimates/](http://viceroy.eeb.uconn.edu/estimates/)) can be used to estimate total unit richness in a population by robustly extrapolating from the _Koe_ classification data. 

* From the unit features extracted by _Koe_, distributions of unit features could be plotted in *R* or *Python* and compared between groups

* In _Excel_ unusual syntax could be identified in the cSPADE table as one means of identifying potential classification errors



