# Publishing Atlascope layers: A guide

This guide walks you through the process of processing and publishing new layers to Atlascope Detroit. It assumes you have already georeferenced an atlas using [OldInsuranceMaps.net](https://oldinsurancemaps.net/).

Here are the key steps involved in processing and publishing a new Atlascope layer:

1. Transform a cloud-optimized GeoTIFF into an XYZ tile pyramid
2. Create spatial metadata for the new atlas layer
3. Publish the XYZ tile to Wasabi
4. Post-process and publish the spatial metadata to Wasabi

Steps 1 through 3 are accomplished via the Python script at `atlascope/atlascopify/atlascopify-detroit.py` inside this repository.

Step 4 is accomplished via the GitHub action at `.github/workflows/update-detroit.yml` inside this repository.

Follow the instructions below to process a test atlas.

## Step 0: Set up your machine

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
sudo chmod a+x path/to/this/detroit-atlascope-metadata/atlascope/atlascopify/atlascopify-detroit.py
```

## Step 1: Run the script

Now let's run th