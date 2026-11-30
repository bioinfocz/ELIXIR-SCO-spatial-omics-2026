# Instructions

A more comprehensive `Wiki` page is now available [here](https://github.com/elixir-europe-training/ELIXIR-SCO-spatial-omics-2026/wiki/Contributor-Wiki).

## The Pixi environment

All practicals share one Pixi environment, defined by `pixi.toml` and `pixi.lock` at the repo root. To add packages, run from the repo root:

```bash
pixi add --no-install <package-name-a> <package-name-b> ...
```

Then run `pixi install` and check that the practical notebooks still execute.

## How to create the container

Go to the main repo directory (not this `docker` directory) and run:

```bash
docker build --platform linux/amd64 -t <YOUR-DOCKERHUB-ID>/elixir-spatial:<version> -f docker/jupyter/Dockerfile .
```

Replace `<YOUR-DOCKERHUB-ID>` with your actual Docker Hub username and `<version>` with the version tag you want to use (e.g., `v1.0`). The image holds the environment for all practicals. Then push it to Docker Hub with e.g. `docker push <YOUR-DOCKERHUB-ID>/elixir-spatial:<version>` so that it is available to pull on Serve.

# Running containers on Serve

The final containers will be run on SciLifeLab [Serve](https://serve.scilifelab.se/). The default accounts you get on Serve only provides maximum 5 Gb Memory and 2 CPU. But we have a test project `test_elixir_spatial` with more resources that Aditya is admin of, so please contact him for access to the project once you have a Serve account. To test run them on Serve, first go to "My Projects", then open "test_elixir_spatial". There find the "Custom App" section and press the button "Create". There you have to fill in some options:

* Mount path: `/home/jovyan/work`
* Hardware: Make sure to have a large enough allocation.
* Port: `8888`
* Image: `docker.io/<YOUR-DOCKERHUB-ID>/elixir-spatial:<version>`
* Title: any suitable title.

The rest of the fields can be left blank.
Click "Submit" and wait for the container to be synced, then you should be able to click "Open App"

Some notes about running on Serve:

* The password for the jupyter lab is `spatial`.
* If you add additional packages to the environment and update the Docker image, you need to create a new version. If the version remains the same, Serve will not update to the latest container version. 
* There is a download script in the root folder (see below) that you can use to fetch the scripts and the data for the tutorials. OBS! It fetches the version found in the main branch of the repo.
* You can move files to/from serve in the GUI, but we have noticed that files are not getting deleted properly. So if you run into problems with disk quota, please check the folder `/home/jovyan/work/.Trash-1000/` and empty it if it contains large files.

# Practical Data

If your practical requires large datasets to be downloaded, we will be hosting them on `Zenodo` so please let us know which files we need to upload to Zenodo. We will consolidate all and add them to the download script. In case you need it beforehand, you can simply open an issue asking for this to be added and we will do it as soon as possible. Once we have an overview of all the datasets needed for all the tutorials we will create a central Zenodo page with all the files. 

# Download Script

`download_labs.sh` lets participants fetch practicals from GitHub into the container's `work/` directory. It can be run interactively or non-interactively via command-line arguments.

## How it works

- The GitHub repo archive is downloaded **once per run** (to a temp file, with a progress bar) and every requested practical is extracted from that local copy — downloading several practicals no longer re-fetches the whole repo each time.
- When you download a practical that has a dataset registered in the manifest (see [Practical datasets](#practical-datasets)), its data is automatically downloaded and unzipped into the central `work/data/` directory.
- Each dataset is stored under its original archive name (e.g. `work/data/Practical0`) and downloaded **only once**: practicals that share a dataset reuse it, and `reset` does not delete the central data by default. Pass `--data` to also delete it; a shared dataset is only removed once no other still-downloaded practical needs it.

## Usage

```
bash download_labs.sh [OPTIONS] [COMMAND]
```

### Options

All options are optional and fall back to the defaults shown below.

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| `-r` | `--repo` | `bioinfocz/ELIXIR-SCO-spatial-omics-2026` | GitHub repository (`OWNER/NAME`) |
| `-b` | `--branch` | `main` | Git branch to download from |
| `-p` | `--parent` | `practicals` | Folder inside the repo that contains the practicals |
| `-l` | `--practicals` | `"0 1 2 3 4 5 8 9"` | Practical numbers (used by the status view and reset-all) |
| `-d` | `--dest` | `work/` | Local destination directory |
| `-f` | `--data-file` | `practical_data.tsv` (next to the script) | TSV manifest mapping practicals to Zenodo dataset URL(s) |

Options must be placed **before** the command:

```bash
bash download_labs.sh --dest ~/mywork --branch dev all
```

### Commands

| Command | Description |
|---------|-------------|
| *(none)* | Open the interactive menu |
| `all` | Download all practicals |
| `0 3 8` | Download specific practicals by number |
| `reset 2` | Delete practical 2 (keeps its downloaded data) |
| `reset all` | Delete all practicals |
| `reset 2 --data` | Delete practical 2 **and** its dataset(s), unless still shared with a practical you're not removing |
| `reset all --data` | Delete all practicals and all downloaded data |

In the interactive menu, the equivalents are `r N` / `R` (reset, keep data) and `rd N` / `RD` (reset and also delete data).

### Examples

```bash
# Interactive menu (default)
bash download_labs.sh

# Download everything to a custom folder
bash download_labs.sh --dest ~/practicals all

# Download practicals 0 and 3 from a feature branch
bash download_labs.sh -b dev 0 3

# Reset practical 5 (keeps its downloaded data)
bash download_labs.sh reset 5

# Reset practical 5 and also delete its dataset (if no other downloaded practical needs it)
bash download_labs.sh reset 5 --data

# Use a custom dataset manifest
bash download_labs.sh --data-file my_data.tsv 0
```

## Practical datasets

Large datasets are hosted on **Zenodo** rather than committed to the repo. Which practical needs which dataset is defined in `practical_data.tsv`, a **tab-separated** file next to the script with one row per practical:

```
Practical	URL
practical_0	https://zenodo.org/records/17641420/files/Practical0.zip?download=1
```

- Column 1 is the practical directory name (`practical_0`, `practical_3`, …); column 2 is the direct download URL of a `.zip` on Zenodo.
- The header row, blank lines, and lines starting with `#` are ignored.
- Use a real **tab** between the two columns, not spaces.

To add a dataset for a practical, upload the `.zip` to Zenodo, copy its download URL, and add a row. Its contents extract to `work/data/<ArchiveName>/`, where `<ArchiveName>` is the zip filename without `.zip` (e.g. `Practical0.zip` → `work/data/Practical0/`); reference it from your notebook via that central path. To use a different folder name, end the URL with `#<name>` (e.g. `...Practical_5.zip?download=1#Practical5` → `work/data/Practical5/`). A URL that is not an archive is saved as is, inside `work/data/<FileName>/`.

Multiple datasets for one practical can be listed as **comma-separated URLs**. To share a dataset between practicals, point them at the **same URL** so it is downloaded only once:

```
practical_0	https://zenodo.org/records/17641420/files/Practical0.zip?download=1
practical_5	https://zenodo.org/records/17641420/files/Practical0.zip?download=1
```

See the [Contributor Wiki](https://github.com/elixir-europe-training/ELIXIR-SCO-spatial-omics-2026/wiki/Contributor-Wiki) for the full walkthrough.

# GitHub Actions

The Docker image is not built by CI; build it locally as described above. `.github/workflows/practicals_html.yml` runs each changed practical with this script and the root pixi env, and commits its HTML export to `practicals/html/`.
