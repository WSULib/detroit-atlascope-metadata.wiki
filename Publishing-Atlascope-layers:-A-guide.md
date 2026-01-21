# Publishing Atlascope layers: A guide

> [!WARNING]
> This entire guide assumes you're using a Mac. Sorry! If you are on Windows, all of this will be transferable, but you'll just have to look up the corresponding commands.

This guide walks you through the process of processing and publishing new layers to Atlascope Detroit. It assumes you have already georeferenced an atlas using [OldInsuranceMaps.net](https://oldinsurancemaps.net/).

Here are the key steps involved in processing and publishing a new Atlascope layer:

1. Transform a cloud-optimized GeoTIFF into an XYZ tile pyramid
2. Create spatial metadata for the new atlas layer
3. Publish the XYZ tile to Wasabi
4. Post-process and publish the spatial metadata to Wasabi

Steps 1 through 3 are accomplished via the Python script at `atlascope/atlascopify/atlascopify-detroit.py` inside this repository.

Step 4 is accomplished via the GitHub action at `.github/workflows/update-detroit.yml` inside this repository.

Follow the instructions below to process a test atlas.

## Set up your machine

Before we do anything fun, you have to set up your local environments so you can run the `atlascopify-detroit.py` script. Not fun, but very important.

### Clone this repository

If you haven't already, clone this repository and `cd` into it.

### Install subprocess dependencies

To run `atlascopify-detroit.py`, install the following:

- [**Allmaps CLI**](https://github.com/allmaps/allmaps/tree/main/apps/cli): This is used to create GeoJSON files from the georeference annotation provided by OldInsuranceMaps.net
- [**GDAL**](https://gdal.org/en/stable/download.html): The Geospatial Data Abstraction Library (GDAL) provides Python bindings for all kinds of geospatial data processing, including the generation of XYZ tile pyramids (GDAL can be tricky to install, if you've never done it before, just FYI/warning)
- [**Mapshaper**](https://www.npmjs.com/package/mapshaper): We use this for some cleaning and housekeeping, e.g., programmatically trimming coordinate precision to a depth of 4 (0.0001)
- [**AWS CLI**](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions): We'll use this to ship processed tile pyramids to LMEC's cloud storage on Wasabi (the instructions here are a bit complex looking, but if you are on a Mac, I think you can just do `brew install awscli`)

These are all dependencies that will be called as [subprocesses](https://docs.python.org/3/library/subprocess.html), or new processes spawned from within the Python script, at various steps of `atlascopify-detroit`.

> [!TIP]
> On Mac, you can confirm that any of these are correctly installed by doing `which allmaps gdalinfo mapshaper aws` ([read more about `which` here](https://en.wikipedia.org/wiki/Which_(command))). For me, these output:
> ```bash
> which allmaps gdalinfo mapshaper aws
> /Users/ian/.nvm/versions/node/v21.5.0/bin/allmaps
> /Users/ian/anaconda3/envs/atlas/bin/gdalinfo
> /opt/homebrew/bin/mapshaper
> /opt/homebrew/bin/aws
> ```
> You can see that I installed Allmaps using `npm`, GDAL using `conda`, and Mapshaper and AWS CLI using `homebrew`.

### Install some dependencies, episode II

> [!NOTE]
> You should use something like [Conda](https://www.anaconda.com/docs/getting-started/working-with-conda/environments) to manage these installations in a specific environment. This tutorial specifically assumes that a reader is using Anaconda (either via [command-line `conda`](https://docs.conda.io/projects/conda/en/stable/commands/index.html) or [Anaconda Navigator](https://anaconda.org/anaconda/anaconda-navigator)) from an environment named `atlas`.

In addition to the `atlascopify-detroit.py` also needs some Python packages installed. This includes:

- Shapely
- GeoPandas
- requests

First, create a new environment. You can do this inside Anaconda Navigator, [or from the command line using](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html):

```bash
conda create --name atlas
conda activate atlas
```

Now, the `atlas` environment should be active. Either install the necessary packages via Anaconda Navigator, or, from inside the `atlascopify/` directory, do:

```bash
pip install -r requirements.txt
```

This should install the necessary packages inside of your `atlas` environment.

### Configure `atlascopify-detroit.py` to be globally executable

Finally, since we want to be able to run this script from anywhere on our machine without typing the whole path to the script every time we use it, go ahead and do ([from this StackOverflow post](https://stackoverflow.com/questions/4718071/how-can-i-run-my-python-script-from-the-terminal-in-mac-os-x-without-having-to-t)):

```bash
sudo chmod a+x local/path/to/detroit-atlascope-metadata/atlascope/atlascopify/atlascopify-detroit.py
```

## Run the script

> [!NOTE]
> For this tutorial, I am using [this Sanborn atlas](https://oldinsurancemaps.net/map/sanborn03985_052) as an example. Since this atlas will be fully processed by the time _you_ do this tutorial, consider choosing another atlas! Or you can just process this one again (but you won't have the same "a-ha" moments, I fear).

Once all the dependencies are installed, this script should basically run reproducibly and with minimal edits to the code itself. There's just one locally-specific path variable that you will need to set before running it. To do so, simply update this path with the location of `detroit-volume-extents.geojson` on your computer:

<img width="1249" height="370" alt="geojson-path" src="https://github.com/user-attachments/assets/e0a503f9-e333-4b28-b1fa-f9ec4f8058d6" />

Before running the script, you should also pick a place on your machine where you're processing atlas layers. This place **must** be outside of a version-controlled git repository, because you'll be saving and storing many gigabytes of spatial data.

From your terminal, navigate to that place and make a new directory called something like `detroit` or `atlases` or `processing-detroit-atlases` or some such.

Then, inside *that* directory, make a new directory with the unique ID of the atlas you are processing. We're going to be processing a Sanborn atlas, Vol. 3, 1950, which has an ID from the Library of Congress of `sanborn03985_052`.

### Step 1a: Download COG

![mkdir-sanborn](https://github.com/user-attachments/assets/091324fa-1a07-4841-9655-59216f72b4e7)

Now, you're ready to---in the parlance of `atlascopify-detroit.py`---"rip it." (`[rip_it](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L50)` is the name of the function that kicks everything off in `atlascopify-detroit.py`, but substantively, we are downloading a cloud-optimized GeoTIFF.)

From inside the `processing` directory (for me, it's called `detroit`), do:

```bash
atlascopify-detroit.py --identifier sanborn03985_052
```

Here, we pass the `--identifier` [switch](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_option) with a value of the ID of the atlas we are processing. You could also do `atlascopify-detroit.py -i sanborn03985_052` and get the same result:

![atlascopify-step-01](https://github.com/user-attachments/assets/74eb0d30-08dd-4648-8f12-dbd501c8f7d8)

In this first step, we are doing a few important things:

1. [Creating a directory structure](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L339) for processing the atlas; specifically, we make
  1. an `output/` directory, which contains everything we will ship to Wasabi
  2. a `tmp/` directory, which contains stuff that is generated during processing, but does not need to be shipped to Wasabi
2. [Downloading the cloud-optimized GeoTIFF](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L66) (COG) from OldInsuranceMaps.net
3. [Creating a boilerplate `tileset.json` file](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L274) (which we'll automatically populate with atlas-specific metadata in a later step)

Nice! All this happens automatically. It might take a few minutes to grab the COG.

### Process extents

Once that's grabbed, you'll be prompted to proceed to the next step called `processExtents`, which you can do by typing "y" and then pressing the `enter` key:

![atlascopify-step-02](https://github.com/user-attachments/assets/a09119bb-2f70-4c92-afac-af8ffce2cbd1)

Now, the script is:

1. [Requesting the atlas' georeference annotation](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L112) from OldInsuranceMaps.net (e.g., [this data](https://oldinsurancemaps.net/iiif/mosaic/sanborn03985_052/graphic-map-of-volumes/?trim=true))
2. [Using the Allmaps CLI to transform the resource coordinates of that georeference annotation into a GeoJSON](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L122) (very cool that we can do this, thanks Bert, thanks Adam)
3. [Doing some light cleaning](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L147) of the GeoJSON and creating some derivative files that will be used to update the canonical `detroit-volume-extents.geojson` later on
4. [Updating the `tileset.json` file](https://github.com/WSULib/detroit-atlascope-metadata/blob/77699137f102acd5a6a99066bd25e1d8d9183578/atlascope/atlascopify/atlascopify-detroit.py#L291) with appropriate metadata

At this point, you could open your file Finder and peek at what's happened:

<img width="1032" height="548" alt="Screenshot 2026-01-21 at 4 08 34 PM" src="https://github.com/user-attachments/assets/54cb8a81-5772-40d5-9e1e-a56f9d77330b" />

You could even try pasting some of the GeoJSON files into a tool like [geojson.io](https://geojson.io/#map=2/0/20), just to provisionally confirm that stuff is looking correct. It is for me!

<img width="1438" height="686" alt="it-works" src="https://github.com/user-attachments/assets/3e490466-3e9f-4cbb-81d1-1be06d3af7e3" />

### Create XYZ

When the `processExtents` function wraps up, you'll be prompted once again to proceed to `createXYZ` by typing "y" and `return`. Go ahead and do that, and you'll initiate the fairly straightforward process, via GDAL, of turning the COG into an XYZ tile pyramid:

![atlascopify-step-03](https://github.com/user-attachments/assets/87919049-e010-4bbc-9fa9-fc7f6b60a1da)

> [!TIP]
> This will take a few minutes to run, but once it's finished, I recommend looking at the XYZ tiles in a tool like QGIS, just to spot-check them and affirm they are appearing as expected. Here's how you can do that:
> 1. Open QGIS and adding the `plates.geojson` file (make sure that the QGIS project is set to project EPSG:3857, which you can do by clicking the globe thing in the lower right-hand corner of the screen)
> 2. In the **Browser**, find "XYZ Tiles", right-click it, and select "New connection"
> 3. Name it something like "__testingNewAtlasLayers", so you can re-use this connection for other atlases
> 4. Paste a path to your XYZ tile directory, using this format: `file:///path/to/the/tiles/detroit/sanborn03985_052/sanborn03985_052/output/tiles/{z}/{x}/{y}.png`. For example, my path looks like this: `file:///Users/ian/Documents/projects/ongoingProjectsLMEC/atlascope/atlascope-x-city/detroit/sanborn03985_052/output/tiles/{z}/{x}/{y}.png`

Congrats! If all has gone well, you should now have three things in your `output` folder:

1. `plates.geojson`: a spatial data file containing the extents of each plate in the atlas
2. `tiles/`: an XYZ tile pyramid directory
3. `tileset.json`: the magic JSON file that Atlascope uses to connect the geospatial extent of a given atlas with its actual XYZ tiles

### Update `detroit-volume-extents`

> ![WARNING]
> In this step, we are automating the process of creating a new feature in the main `detroit-volume-extents.geojson` file inside this repository. It's automated through a pretty exact mimicry of what a person would do to update this file: that is, the script is going, "Okay, duplicate the most recent feature by copy-paste, then update the geometry to match the `plates` file of the atlas we're currently processing, then update each of the properties according to the metadata that's publicly exposed on the Library of Congress website.
> 
> That said, it is really playing with live ammo. I recommend running it first with somebody who knows what they are doing, just so you can see how it's supposed to work. If you ever need to undo or roll back a change that happens in this step, you should be able to do so by opening GitHub Desktop and discarding changes to the `detroit-volume-extents.geojson` file.

After XYZ tiles have been made, you are prompted again to proceed to `writeToExtents`. **Before you proceed, double-check that you have updated the path variable described at the very beginning of Step 1!**

Once you're ready, go ahead and type "y" then click `return` to proceed.

It will be over in a couple of seconds, but this very important part of the script has just updated the `detroit-volume-extents.geojson` file inside of your cloned `detroit-atlascope` repository.

Let's inspect this. In a text editor like VS Code, open the `detroit-volume-extents.geojson` file. You should see something like this:

<img width="1423" height="932" alt="extents-one-line" src="https://github.com/user-attachments/assets/aaf5f1b1-50cb-4d57-abb0-c1de10f9eaf3" />

If you do `option+shift+f`, this should pretty print the JSON. Scroll to the top, and you should see that a new `feature` has been added to this file, with a bunch of values that include `sanborn03985_052`: hey, that's the atlas we are processing!! Woohoo!

<img width="1423" height="932" alt="extents-pretty" src="https://github.com/user-attachments/assets/6a04de36-db18-41d8-b3da-318f8afba0d0" />

Try dropping this GeoJSON into [geojson.io](https://geojson.io/#map=11.64/42.3778/-83.0173). You should get a nicely formatted, cleanly dissolved multifeature multipolygon containing all of the atlases that previously existed in Atlascope Detroit, plus the one you are currently processing.

> [!NOTE]
> At this point, you should always look at the metadata in the GeoJSON file just to confirm that the key-value pairs are presenting correctly. For instance, because of the nature of Sanborn atlases, the LoC's metadata for creation date can be misleading. It's listed for this atlas as `1950`, even though the atlas was *made* in 1921. In this tutorial, I'm going to hand-edit that `year` field to be `"year": "1921 (1950)"`, to indicate that the atlas has been updated to 1950. Up to you if you want to keep this convention.

Once you feel good about this GeoJSON file, you can commit it to the metadata repository. I suggest including a clear description of what was changed in case you have to go roll anything back:

<img width="1072" height="772" alt="github-desktop-commit" src="https://github.com/user-attachments/assets/929dfc42-8a2e-4d5a-baed-c65555e1804b" />

### Step 2: Ship to production

At this point, it's worth pausing to revisit those key steps that we sketched out at the beginning:

1. Transform a cloud-optimized GeoTIFF into an XYZ tile pyramid
2. Create spatial metadata for the new atlas layer
3. Publish the XYZ tile to Wasabi
4. Post-process and publish the spatial metadata to Wasabi

We can cross off #1 and #2, so all that's left is publishing stuff to Wasabi:


1. ~~Transform a cloud-optimized GeoTIFF into an XYZ tile pyramid~~
2. ~~Create spatial metadata for the new atlas layer~~
3. Publish the XYZ tile to Wasabi
4. Post-process and publish the spatial metadata to Wasabi

### Publish XYZ tile to Wasabi

There's a function in the `atlascopify-detroit` script that will ship everything to Wasabi. When you do it, you will use LMEC credentials. They're in this repository as "secrets", and I can also send them to you securely another way. You'll need those secrets to wire up AWS CLI.

If you haven't yet installed the AWS CLI, you can install with `homebrew`:

```bash
brew install awscli
```

Then, from your terminal:

```bash
aws configure
```

Enter the following:

1. AWS Access Key ID: `Enter your Wasabi access key`
2. AWS Secret Access Key: `Enter your Wasabi secret key`
3. Default region name: `us-east-2`
4. Default output format [None]: `You can leave this blank!`

Now that you've got AWS CLI wired up, you can run the following from inside the same directory (e.g., the root of your atlas processing directory):

```bash
atlascopify-detroit.py --step write-to-wasabi -i sanborn03985_052
```

You should see something like:

![wasabi](https://github.com/user-attachments/assets/ba5a38c2-c543-42b8-a7b4-9b3dd7f6ac5a)

... and it's gonna go on like that for a while. It's recursively adding every `png` in the XYZ tile pyramid to a Wasabi cloud storage bucket dedicated to Atlascope Detroit---and once it's done, we can scratch off the third item on our list:

1. ~~Transform a cloud-optimized GeoTIFF into an XYZ tile pyramid~~
2. ~~Create spatial metadata for the new atlas layer~~
3. ~~Publish the XYZ tile to Wasabi~~
4. Post-process and publish the spatial metadata to Wasabi

All that's left is post-processing and shipping spatial metadata. And this one is super easy!

### Post-process and ship spatial metadata

This step happens entirely in a GitHub action. Click the "Actions" tab of this repository, then click the "write-detroit-volume-extents.geojson to production on Wasabi" action:

<img width="975" height="579" alt="extents-to-production" src="https://github.com/user-attachments/assets/a5e39607-e46d-478a-aa2c-939d1baec65d" />

Once you do that, this little "Run Workflow" button should appear on the right-hand side of the screen. Click it until you can click the green button! I don't know why you have to click so many buttons in weird ways to do this.

<img width="1090" height="372" alt="run-workflow" src="https://github.com/user-attachments/assets/0c082508-7d9a-4f07-a134-12be462230df" />

You can refresh the page to see how the workflow is progressing. Basically, it is 1) installing a bunch of dependencies in a virtual GitHub machine, 2) processing the spatial metadata that you just committed to the GitHub repo into more efficient formats (e.g., we turn a bunch of GeoJSON files into more lightweight, topologically optimized TopoJSON files), and 3) uploading all that stuff to Wasabi.

## Did it work?

To check if it all worked, go to the Atlascope Detroit staging site at <https://atlascope-detroit-staging.netlify.app> and see for yourself. Looks good to me; when I started this whole process, there were two atlases..... and now there are three! Woohoooooo!!!!

<img width="1207" height="614" alt="three" src="https://github.com/user-attachments/assets/59f9d90a-3da3-472f-a7be-617c11cb329f" />

Happy Atlascopifying!

> Questions, concerns, comments, etc. -> ispangler@leventhalmap.org