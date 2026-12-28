# 2026 Work Journal

This is my public work journal.
This journal is about:

* my work as a Research Software Engineer with Dr. Susan Allen in the
  Department of Earth, Ocean and Atmospheric Sciences at the University of British Columbia
* my open-source activities
* occasional notes about life in general


## January

### Week 1

#### Thu 1-Jan-2026

**Statutory Holiday** - New Year's Day

Juan de Fuca Beach House

##### SalishSeaCast

* `crop_gribs 12` was delayed ~2h due to 1 unprocessed file
* `collect_river_data SquamishBrackendale` got empty time series
* manual `rsync` of dec25 tarball finished in `tmux` session on `skookum`



#### Fri 2-Jan-2026

Juan de Fuca Beach House to Vancouver

##### SalishSeaCast

* `crop_gribs 06` failed with 484 files unprocessed
  * only consequence was no `forecast2` runs
* `collect_river_data SquamishBrackendale` got empty time series
* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.17 m at 06:35 at Sandy Cove; 0 m/s E wind at Sandy Cove



#### Sat 3-Jan-2026

##### SalishSeaCast

* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.49 m at 07:15 at Sandy Cove; 1 m/s S wind at Sandy Cove
* manually re-ran `crop_gribs 06 2026-01-02 --backfill --debug` to backfill from yesterday's failure



#### Sun 4-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series
* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.31 m at 08:25 at Sandy Cove; 3 m/s SSW wind at Sandy Cove



### Week 2

#### Mon 5-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series
* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.31 m at 08:25 at Sandy Cove; 3 m/s SSW wind at Sandy Cove
* `crop_gribs 00` failed due to no directory to watch at 13:44
  * file system sluggishness? I had failures from some ERDDAP tests too...
  * re-ran manually at ~16:30


##### Miscellaneous

* tested single point time series graphs of DIC from ERDDAP in preparation for mtg tomorrow with
  Yayla of CIOOS
  * success from 1jan07 within processing time limit: 32d, 60d, 90d, 96d
  * inconsistent success/failure from 1jan07 within processing time limit: 120d
  * failure from 1jan07 within processing time limit: 125d, 127d, 135d, 151d
* tested single point time series netCDF request for all carbon variables from ERDDAP
  * failure from 1jan07 within processing time limit: 96d, 90d, 60d, 46d
  * success from 1jan07 within processing time limit: 1d, 2d, 5d, 10d, 20d, 31d, 38d
* installed Pixi on `skookum`
  * used it to install improved cli tools in global environments:
    * `pixi global install eza`
    * `pixi global install fd-find`
    * `pixi global install bat`
    * `pixi global install ripgrep`
    * `pixi global install fzf`


##### NEMO-Cmd

* continued changing to use Pixi for project & env mgmt; PR#121
  * updated README re: Pixi and command processor packages that extend `NEMO-Cmd`


##### Security Updates

* Squash-merged dependabot PRs to update `filelock` to 3.20.1 re: CVE-2025-68146
  Time-of-Check-Time-of-Use (TOCTOU) race condition symlink attack vulnerability
  * SOG-forcing


##### Reshapr

* continued writing example use docs for extractions from research runs on `nibi`



#### Tue 6-Jan-2026

Worked at ESB while Rita was at home

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series
* `grib_to_netcdf nowcast+` failed due to missing 00 GRIB file
  * re-run of `crop_gribs 00` did nothing
* recovery:
  <!-- markdownlint-disable MD031 -->
  ```bash
  crop_gribs 00 --backfill
  grib_to_netcdf nowcast+
  upload_forcing nowcast+ arbutus
  upload_forcing nowcast+ robot.nibi
  upload_forcing nowcast+ orcinus
  upload_forcing nowcast+ optimum
  ```
  <!-- markdownlint-enable MD031 -->
* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.33 m at 08:55 at Sandy Cove; 3 m/s SSW wind at Sandy Cove


##### NEMO-Cmd

* squash-merged PR#121 re: changing to use Pixi for package & env mgmt
* changed dev env on `kudu` to use Pixi
  * `pixi run 'echo $CONDA_PREFIX/libexec/conda'` helps with that


##### Miscellaneous

* MOAD group mtg; see whiteboard
* changed `alineisabelle` from member of UBC-MOAD on GitHub to Outside Collaborator
  * disappeared from Members list
* Zoom w/ Yayla re: data for CIOOS OA data portal
  * evaluate putting climatology datasets on ERDDAP - **TODO**
* installed Pixi on `kudu`
* updated `kudu` PyCharm to 2025.3.1


##### Security Updates

* Squash-merged dependabot PRs to update `bokeh` to 3.8.2 re: CVE-2026-21883
  Cross-Site WebSocket Hijacking (CSWSH) vulnerability
  * MoaceanParcels
  * Reshapr
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `pynacl` to 1.6.2 re: CVE-2025-69277
  mishandled elliptic curve point validity check vulnerability
  * SalishSeaNowcast


##### SalishSeaNowcast

* issue#310 re: deprecation of `trapz()` in `nowcast.analyze` module is major as of the release
  numpy-2.4.0 in which the deprecation expired


##### SalishSeaCmd

* started planning to use Pixi for package & env mgmt



#### Wed 7-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series
* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.18 m at 09:25 at Sandy Cove; 2 m/s SW wind at Sandy Cove


##### Miscellaneous

* confirmed that changing `alineisabelle` from member of UBC-MOAD on GitHub to Outside Collaborator
  removed them
  * perhaps it sent them an invitation to become an outside collaborator, but Aline has not been
    publicly active on GitHub since they stopped working with us in apr21


##### SalishSeaNowcast

* fixed issue#310 re: deprecation of `trapz()` in `nowcast.analyze`; PR#410
  * easy fix: just changed `trapz()` to `trapezoid()` and tests passed


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * thrash because PyCharm 2025.3.1 stopped including `PYTHONPATH` in `sys.path` so imports from
    `salishsea_tools` fail
    * work-around is to explicitly add `SalishSeaTools/` path - *ugly*
    * see https://youtrack.jetbrains.com/projects/PY/issues/PY-85114/Project-root-and-source-roots-are-not-available-to-Jupyter-notebooks
  * adjusted row 19 tile 7
    * reviewed row 19 changes with Susan
  * added row 20 - Union Bay to Jervis
    * reviewed work needed with Susan


##### SalishSeaCmd

* started changing to use Pixi for package & env mgmt; PR#121
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
  * clean up `.gitignore`
  * add `.gitattributes` to VCS
  * `pixi import envs/environment-hpc.yaml --format conda-env` to get minimal packages in default environment
    * that created tables for a feature called `salishsea-cmd`
    * had to edit `pyproject.toml` to get things set up for the `default` feature
    * deleted `pip` from dependencies table
    * `pixi add --editable --pypi "NEMO-Cmd@git+https://github.com/SalishSeaCast/NEMO-Cmd.git"`
      to install NEMO-Cmd from GitHub
  * `pixi install` created the env and the lock file
    * confirmed with `pixi run salishsea --version`
  * deleted `envs/environment-hpc.yaml`
  * configured PyCharm:
    * `pixi add pixi-pycharm`
    * set `conda` executable to output of `pixi run 'echo $CONDA_PREFIX/libexec/conda'`
    * renamed interpreter in PyCharm UI to `SalishSeaCmd:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly`
    * `pixi workspace environment add test --feature test --solve-group default`
    * `pixi run -e test pytest` works
      * revealed a new DeprecationWarning re: the `namespace` parameter in `cliff.commandmanager.CommandManager`
        * created issue#122
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports
  * added envs for Python 3.12 and 3.13 testing:
    * relax Python version in default env from `"3.14.*"` to `"*"`
    * `pixi add --feature py312 python=3.12`
    * `pixi workspace environment add test-py312 --feature py312 --feature test`
    * `pixi add --feature py313 python=3.13`
    * `pixi workspace environment add test-py313 --feature py313 --feature test`
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
  * `pixi add --feature py314 python=3.14`
  * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`



#### Thu 8-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series


##### Miscellaneous

* UBC-IOS modeling mtg
  * Mike Foreman: Update on tidal issues with WCVI FVCOM model
  * oscillations in semi-diurnal amplitudes & phases


##### Security Updates

* Squash-merged dependabot PRs to update `urllib3` to 2.6.3 re: CVE-2026-21441
  decompression-bomb in redirect response vulnerability
  * SalishSeaCmd
  * AtlantisCmd
  * salishsea-site
  * NEMO_Nowcast
  * SalishSeaNowcast
  * Reshapr
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * MOAD/docs
  * MoaceanParcels
  * moad_tools
  * cookiecutter-analysis-repo
  * FUN
  * SalishSeaCast/docs
  * cookiecutter-MOAD-pypkg
  * NEMO-Cmd
  * cookiecutter-djl-pypkg
  * SOG-Bloomcast
  * erddap-datasets



#### Fri 9-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series


##### Miscellaneous

* ERDDAP showcase:
  * Mathew Biddle: remote replication of datasets
    * https://docs.google.com/presentation/d/1MR500hnf2ya2jEzqAoXLT0Pn8I0l6Hcnrxtmew14ABE/edit?usp=sharing
    * IOOS ERDDAP admin
    * `EDDGridFromERDDAP` and `EDDTableFromERDDAP`
      * like symlinks from other servers
      * copies and caches metadata from source servers; forwards data requests to source servers
    * `EDDTableCopy`
      * makes local copies of table datasets
      * reduces load on source servers
      * allows granularity configuration
    * `cacheFromUrl`
      * datasets constructed from HTTP servers
      * downloads files
      * primarily about facilitating cloud data
  * Madison Richardson: Complex ERDDAP dataset configuration example
    * automating access to password protected ERDDAP datasets
    * Selenium WebDriver
  * Giulo Verazzo: ERDDAP CMS
    * web app for users to manage dataset XML generation from netCDF and CSV without
      XML knowledge/editing and server file system access
    * essentially a form version of the XML generation script
  * library to guess standard names based on variable names and provide attrs
    * https://github.com/gulfofmaine/standard_knowledge


##### SalishSeaCmd

* continued changing to use Pixi for package & env mgmt; PR#121
  * added `docs` feature and env based on `environment-test.yaml` and `environment-rtd.yaml`
    * `pixi add --feature docs sphinx=8.1.3 sphinx-notfound-page=1.0.4 sphinx-rtd-theme=3.0.0`
    * `pixi add --feature docs --pypi commonmark recommonmark readthedocs-sphinx-ext`
    * `pixi workspace environment add docs --feature docs --solve-group default`
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * Updated `source_suffix` in Sphinx configuration re: support for multiple file types
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * deleted `envs/environment-rtd.yaml`
  * deleted `envs/environment-test.yaml`
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pre-commit`
    * `pixi add --feature dev pytest pytest-cov pytest-randomly`
    * `pixi add --feature dev sphinx=8.1.3 sphinx-notfound-page=1.0.4 sphinx-rtd-theme=3.0.0`
    * `pixi workspace environment add dev --feature dev --solve-group default`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
  * removed `salishsea-cmd` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-dev.yaml`
  * dropped `pytest.ini` because its job was to exclude `NEMO-Cmd` tests in `envs./src/` on GitHub
    from discovery, and that's no longer an issue
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt via`pip list`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * renamed `development.rst` to `pkg_development.rst`
  * updated installation docs and installation paragraph of README to use Pixi



#### Sat 10-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series


##### Security Updates

* Squash-merged dependabot PRs to update `pypdf` to 6.6.0 re: GHSA-4xc4-762w-m6cg
  long runtime vulnerability
  * SalishSeaNowcast


##### SalishSeaCmd

* continued changing to use Pixi for package & env mgmt; PR#121
  * tested updating NEMO-Cmd to latest commit on GitHub:
    * `pixi update nemo-cmd`  # note that the package name is case- and hyphen-sensitive
  * updated use docs to `pixi run salishsea ...`
  * added Pixi badges to README and dev docs
  * changed `salishsea` command definitions in generated `bash` scripts to use `pixi run -m ...`
    by using `Path(__file__).parent.parent` in `run.py`


#### Sun 11-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series
* `get_onc_ferry TWDP` failed due to incompatible boolean index array shape
  * may indicate resumption of data stream
* `collect_weather 18 2.5km` failed at 13:33 in `fix_perms()` due to not finding gid for group `sallen`
* `crop_gribs 18` timed out at 15:50 with 288 files unprocessed


##### SalishSeaCmd

* continued changing to use Pixi for package & env mgmt; PR#121
  * tested doing a SalishSeaCast run on `fir` using the `pixi` branch
    * deleted `NEMO-Cmd` clone
    * uninstalled `mamba` and `conda`
    * `pixi run -m ~/MEOPAR/SalishSeaCmd salishsea run ./fir-example.yaml \
        /scratch/dlatorne/MEOPAR/results/01mar23-11x32-salishsea-pixi-real --debug`
    * success!!!



### Week 3

#### Mon 12-Jan-2026

##### SalishSeaCast

* automation stopped when yesterday's `crop_gribs 18` timed out
  * yesterday's `collect_weather 18 2.5km` is still running
  * recovery started at 09:35:
  <!-- markdownlint-disable MD031 -->
  ```bash
  pkill -f collect_weather  # stalled 18Z process
  # move /results/forcing/atmospheric/continental2.5/GRIB/20260111/18 aside
  crop_gribs 18 --fcst-date 2026-01-11
  download_weather 18 2.5km 2026-01-11 --backfill
  # skipped 1km downloads because the files are no longer available on the ECCC server
  fd --type f . /SalishSeaCast/datamart/hrdps-continental/18 -X rm
  collect_weather 00 2.5km 2026-01-12 --backfill
  crop_gribs 00 --backfill
  pkill -f collect_weather  # 06Z process that is looking for files that have already been downloaded
  collect_weather 06 2.5km 2026-01-12 --backfill
  # crop_gribs 06 stalled with 1 file unprocessed so I killed it and re-ran it
  # wait for forecast2 runs to finish
  pkill -f collect_weather  # 12Z process that is looking for files that have already been downloaded
  collect_weather 12 2.5km 2026-01-12 --backfill
  ```
  <!-- markdownlint-enable MD031 -->
* `collect_river_data SquamishBrackendale` got empty time series


##### SalishSeaCmd

* continued changing to use Pixi for package & env mgmt; PR#121
  * dropped `NEMO-Cmd` from `vcs revisions` stanza of YAML files in docs
  * added docs re: `pixi run -m` flag


##### `nibi`

* changed my installation to use Pixi for `SalishSeaCmd`
  * deleted `NEMO-Cmd` clone
  * `mamba env remove -n salishsea-cmd`
  * deleted `--user` install elements from `NEMO-Cmd` and `SalishSeaCmd`


##### Miscellaneous

* updated PyCharm to 2025.3.1.1 on `khawla`
* started reviewing Tall's paper



#### Tue 13-Jan-2026

Worked at ESB

##### SalishSeaCast

* Fraser buoy relative humidity sensor stopped reporting before 04:35
* `collect_river_data SquamishBrackendale` got empty time series
* `crop_gribs 18` timed out with 144 file unprocessed ~7m before `collect_weather 8 2.5km` finished
  * recovery started at ~19:35:
  * `crop_gribs 18 --backfill`


##### SalishSeaCmd

* squash-merged PR#121 re: changing to use Pixi for package & env mgmt


##### Miscellaneous

* MOAD group mtg; see whiteboard
* continued reviewing Tall's paper


##### MOAD/docs

* planned changing to use Pixi for deps & env mgmt; PR#
* planned updates re: Pixi replacing `conda/mamba`



#### Wed 14-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series


##### Security Updates

* Squash-merged dependabot PRs to update `virtualenv` to 20.36.1 re: CVE-2026-22702
  Time-of-Check-Time-of-Use (TOCTOU) race condition symlink attack vulnerability
  * cookiecutter-MOAD-pypkg
  * moad_tools
  * NEMO_Nowcast
  * MoaceanParcels
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * FUN
  * SalishSeaCast/docs
  * AtlantisCmd
  * salishsea-site
  * SalishSeaNowcast
  * Reshapr
  * MOAD/docs
  * gha-workflows
  * NEMO-Cmd
  * SalishSeaCmd
  * erddap-datasets
  * SOG-forcing
* Squash-merged dependabot PRs to update `filelock` to 3.20.3 re: CVE-2026-22701
   (another) Time-of-Check-Time-of-Use (TOCTOU) race condition symlink attack vulnerability
  * AtlantisCmd
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs
  * MOAD/docs
  * salishsea-site
  * Reshapr
  * SalishSeaTools
  * gha-workflows
  * cookiecutter-MOAD-pypkg
  * MoaceanParcels
  * NEMO_Nowcast
  * moad_tools
  * SalishSeaNowcast
  * FUN
  * NEMO-Cmd
  * SalishSeaCmd
  * erddap-datasets
  * SOG-forcing


##### Miscellaneous

* updated Pixi on `khawla` to 0.63.0


##### SalishSeaCast/docs

* changed to use Pixi for deps & env mgmt; PR#74 - squash-merged
  * `pixi init --import environment-rtd.yaml` to create `pixi.toml`
  * `pixi add --pypi commonmark recommonmark readthedocs-sphinx-ext`
  * cleaned up `pixi.toml`:
    * drop `nodefaults` channel
    * add `"osx-64", "osx-arm64", "win-64"` to platforms list
    * drop `version`
    * add `readme`, `repository`, `documentation`
    * dependencies:
      * add comments re: `pre-commit`, `*sphinx*` and `pypi-dependencies`
  * clean up `.gitignore`
  * add `.gitattributes`, `pixi.lock` and `pixi.toml` to VCS
  * installed `pre-commit` to run from `default` env
    * `pixi run pre-commit install`
  * added `check-toml` to `.pre-commit-config.yaml`
  * added tasks for common docs work:
    * `pixi task add docs make clean html`
    * `pixi task add linkcheck make clean linkcheck`
  * added `.pixi` to `exclude_patterns` in `conf.py`
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * deleted `environment-rtd.yaml`
  * removed `salishseacast-docs` conda env from `khawla`
  * added task to update `requirements.txt via`pip list`
    * `pixi task add update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * added Pixi badges to README
* fixed broken and redirected links; PR#75 - squash-merged
  * dropped `mercurial.el` section
  * dropped references to `Marlin` tool and added deprecation warnings to `NEMO` and `XIOS-2`
    repo maintenance sections
  * updated various other links
  * added `www.alliance.ca` and `www.emacswiki.org` patterns to linkcheck ignore list when it runs
    on GHA because those domains rate limit or block requests from GitHub Actions runners
* updated `nibi` setup docs re: Pixi replacing `conda/mamba`; PR#76 - squash-merged
  * drop cloning `NEMO-Cmd`
  * replace install & config of Miniforge with Pixi
    * include note about running commands with `pixi run`
  * fix link to docs about SS-run-sets; i.e. "SalishSea/ Directory repo"
  * change example `salishsea run` command to `pixi run -m $HOME/MEOPAR/SalishSeaCmd salishsea run`




#### Thu 15-Jan-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed ~2h due to 1 unprocessed file
* `collect_river_data SquamishBrackendale` got empty time series


##### Miscellaneous

* updated Pixi on `khawla` to 0.63.1
* Alliance Townhall
  * Michael Schell, new CEO opening remarks
    * emergency MD
    * Alliance is changing from start-up mindset to sustaining mind-set
    * sovereign AI
  * Felipe Pérez-Jostov
    * UofT expanding `trillium` GPUs
    * distributed storage and compute grid
      * S3-object store
      * centred on 5 national data centres
        * UofT, Waterloo, SFU, UVic, UQAM, I think
    * AI research software and training support
    * Canadian Research Data Platform (CRDP)
      * Research Activity Identifiers (RAiD)
      * National Data Spaces pilot in progress
      * expand storage by >160 Pb
  * Stephen Wu
    * AI Sovereign Compute Infrastructure Program
    * generational investment
* helped Tall with `pickle` and Numpy issues



#### Fri 16-Jan-2026

##### SalishSeaCast

* `collect_river_data SquamishBrackendale` got empty time series


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * adjusted row 20 tiles 4, 7, 8 & 9
    * reviewed row 20 changes with Susan
  * added row 21 - Comox Harbour to Malibu
    * reviewed work needed with Susan
  * adjusted row 21 tiles 4 & 5
    * reviewed row 20 changes with Susan
  * added row 22 - Saratoga Beach to Head of Jervis Inlet
    * reviewed work needed with Susan


##### Miscellaneous

* helped Tall with adapting to changes in `evaltools.matchData()`
* helped Raisha with repo locations for her paper repo
  * granted access to Zenodo app in SS-Atlantis GitHub org
* decided *not* to enable `write: content` in SalishSeaCast org for Sentry Seer product


##### Security Updates

* Squash-merged dependabot PRs to update `distributed` to 2026.1.1 re: CVE-2026-23528
  Jupyter + Dask XSS vulnerability
  * SalishSeaNowcast
  * MoaceanParcels
  * Reshapr



#### Sat 17-Jan-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed ~2h due to 1 unprocessed file
* `collect_river_data SquamishBrackendale` got empty time series
* `upload_forcing orcinus` failed for `forecast2` and `nowcast+`
* `download_results arbutus nowcast` at 10:12 failed due to power outage
  * automation stopped



#### Sun 18-Jan-2026

##### SalishSeaCast

* `arbutus` dashboard is back
  * VMs were restarted at about 20:00



### Week 4

#### Mon 19-Jan-2026

##### SalishSeaCast

* started automation recovery and runs backfilling on `arbutus` at ~10:40:
  * `arbutus`:
    * updated system packages on `nowcast0` and auto-removed old packages
    * confirmed date, time and timezone: `timedatectl status`
    * confirmed envvars
    * mounted shared storage
      * `sudo mount /dev/vdc /nemoShare` stalled
        * I interrupted it, but it appears to have been successful
        * `nemoShare` volume appears to be stuck in "Attaching" state
    * started NFS service
    * used `mountpoint /nemoShare/MEOPAR` in bash look to confirm that `nowcast*` and `fvcom*` VMs were
      reachable
    * mounted shared storage on compute VMs via bash loops
  * `skookum`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    make_forcing_links arbutus ssh 2026-01-17
    download_results arbutus nowcast 2026-01-17  # extremely slow
    ```
    <!-- markdownlint-enable MD031 -->
    * forecast/17jan26 run failed due to executable now found on `nowcast9` (that I forgot about!)
    <!-- markdownlint-disable MD031 -->
    ```bash
    make_forcing_links arbutus ssh 2026-01-17
    upload_forcing arbutus nowcast+ 2026-01-18
    upload_forcing robot.nibi nowcast+ 2026-01-18
    upload_forcing orcinus nowcast+ 2026-01-18  # failed due to key format; an orcinus issue
    upload_forcing optimum nowcast+ 2026-01-18
    upload_forcing arbutus nowcast+ 2026-01-19
    upload_forcing robot.nibi nowcast+ 2026-01-19
    upload_forcing optimum nowcast+ 2026-01-19
    ```
    <!-- markdownlint-enable MD031 -->



#### Tue 20-Jan-2026

Worked at ESB while Rita was at home

##### Miscellaneous

* SFU-Alliance webinar:
  * Intro to Python Visualization Libraries
  * Alex Razoumov, SFU
  * Alliance Vis Team:
    * https://ccvis.netlify.app/
      * lots of past webinar recordings
    * https://docs.alliancecan.ca/wiki/Visualization
      * links to docs for various tools/libraries/packages
  * this year's series: https://folio.vastcloud.org/winterseries
  * no recordings, but slides posted
  * Python, ParaView, VMD & Gelphi (specialty tools), web
  * Python:
    * matplotlib
      * seaborn
        * for stats
        * static plots only
        * harder to customize than matplotlib
      * plotnine: grammar of graphics
        * ggplot2
    * javascript
      * plotly
        * interactive plots
        * open source engine & API
        * web dashboards via Dash
      * vega-altair
        * grammar pf graphics
    * OpenGL?
      * ParaView & VisIt
      * based on VTK
      * intro to ParaView on 6-Feb
  * VTK
    * C++ with bindings for Tcl, Java, Python, Javascript (partial)
    * ParaView is a GUI for VTK
    * legacy ASCII, current XML, in-dev HDF5
  * Alex is a huge ParaView fan
  * Python scripting of ParaView is well supported to replace interactive use
    * Python interpreter is integrated in ParaView, independent of system/env Python
  * web viz:
    * trame server/client framework
    * plug-ins for most libraries
  * exclusions:
    * cartopy
    * geoplot
    * Julia
    * Chapel
    * non-open-source
    * AI
* MOAD group mtg; see whiteboard
* replied to email from Charles about memory requirements for SalishSeaCast and guesses about scaling
  for NE Pacific MOM6/Cobalt
* had a visit from Pal
* finished reviewing Tall's paper


##### Security Updates

* Squash-merged `pre-commit` PRs to update `black` to 26.1.0 re: style updates & bug fixes
  * NEMO_Nowcast
  * salishsea-site
  * erddap-datasets
  * NEMO-Cmd
  * SalishSeaCmd
  * SalishSeaTools
  * cookiecutter-MOAD-pypkg
  * gha-workflows
  * SOG-Bloomcast-Ensemble
  * MoaceanParcels
  * Reshapr
  * SalishSeaNowcast
  * moad_tools
  * AtlantisCmd



#### Wed 21-Jan-2026

Intake interview and VO2 max test for SPARC Program

##### Miscellaneous

* helped Becca on Slack with SalishSeaCmd setup on `nibi`


##### MOAD/docs

* started changing to use Pixi for deps & env mgmt; PR#62
  * `pixi init --import environment-rtd.yaml` to create `pixi.toml`
  * `pixi add --pypi commonmark recommonmark readthedocs-sphinx-ext`
  * cleaned up `pixi.toml`:
    * drop `nodefaults` channel
    * add `"osx-64", "osx-arm64", "win-64"` to platforms list
    * drop `version`
    * add `readme`, `repository`, `documentation`
    * dependencies:
      * add comments re: `pre-commit`, `*sphinx*` and `pypi-dependencies`
  * clean up `.gitignore`
  * add `.gitattributes`, `pixi.lock` and `pixi.toml` to VCS
  * installed `pre-commit` to run from `default` env
    * `pixi run pre-commit install`



#### Thu 22-Jan-2026

##### Miscellaneous

* emailed my comments on Tall's paper
* helped Vicente with connection problems to `nibi`


##### MOAD/docs

* continued changing to use Pixi for deps & env mgmt; PR#62
  * added `check-toml` to `.pre-commit-config.yaml`
  * added tasks for common docs work:
    * `pixi task add docs make clean html`
    * `pixi task add linkcheck make clean linkcheck`
  * added `.pixi` to `exclude_patterns` in `conf.py`
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * deleted `environment-rtd.yaml`
  * removed `moad-docs` conda env from `khawla`
  * added task to update `requirements.txt via`pip list`
    * `pixi task add update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * update `contributing.rst`
    * similar to changes in `pkg_development.rst` in `SalishSeaCmd`
  * added Pixi badges to README
* updated redirected links; PR#63



#### Fri 23-Jan-2026

##### Security Updates

* Squash-merged dependabot PRs to update `wheel` to 0.46.2 re: CVE-2026-24049
  arbitrary file permissions alteration vulnerability
  * cookiecutter-analysis-repo
  * SalishSeaNowcast
  * cookiecutter-MOAD-pypkg
  * SOG-Bloomcast
  * SOG-forcing
* updated Pixi on `khawla` to 0.63.2


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * adjusted row 22 tile 5
    * reviewed row 22 changes with Susan
  * added row 23 - Stories Beach to Desolation Sound
    * reviewed work needed with Susan
  * adjusted row 23 tiles 4 to 7
    * reviewed row 23 changes with Susan
  * added row 24
    * reviewed work needed with Susan
  * adjusted row 24 tiles 4 to 6
    * reviewed row 24 changes with Susan



#### Sat 24-Jan-2026

##### SalishSeaCast

* `collect_weather 2.5km 12` was still running at 11:00
  * no 12Z files downloaded
  * no 12Z files on hpfx
  * `crop_gribs 12` timed out at 11:13 with 528 files unprocessed
  * re-started `crop_gribs 12` at ~11:25
  * 12Z files started arriving at ~12:00
    * `crop_gribs 12` is seeing them
* cleaned `/SalishSeaCast/datamart/hrdps-continental/12/` with
  `fd --type f . /SalishSeaCast/datamart/hrdps-continental/12 -X rm`



#### Sun 25-Jan-2026

##### SalishSeaCast

* `collect_river_data Englishman` got empty time series


##### Miscellaneous

* bought M4 MacBook Air and started setting it up
  * works great for Zwift with display on the big screen



### Week 5

#### Mon 26-Jan-2026

##### Miscellaneous

* continued setup of Air


##### SalishSeaCast

* `collect_river_data Englishman` got empty time series


##### Reshapr

* continued writing example use docs for extractions from research runs on `nibi`; PR169
  * GHA test failed, probably due to update to `pandas=3.0.0`



#### Tue 27-Jan-2026

Worked at ESB

##### SalishSeaCast

* `collect_river_data Englishman` got empty time series
* `crop_gribs 12` was delayed until ~10:15 due to 1 unprocessed file
* `make_turbidity_file` failed due to insufficient obs for 27jan


##### Reshapr

* created issue#179 re: TypeError in `core.extract._calc_resampled_time_coord()` due to unsupported
  division of `pandas._libs.tslibs.offsets.Day` by `int`
  * almost certainly due to `pandas=3.0.0`
  * may be able to resolve this by converting frequencies in days to hours before division by 2
* Jose asked if there is a way to extract variable values at a list of points
  * can we create an xarray Dataset with discrete (depth, y, x) values that have series for their
    time value?
* updated milestone v25.3 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones
* pinned `pandas<3.0.0`; PR#180 - squash-merged
  * tested GHA workflows via change in `environment-test.yaml`
  * added pin to other environments
* asked Susan & Jose and the group to review example use docs for extractions from research runs on
  `nibi`; PR169


##### Miscellaneous

* read `pandas=3.0.0` release notes
  * couldn't figure out how offset arithmetic is being handled in xarray now in a compatible way
* MOAD group mtg; see whiteboard
* tried to update PyCharm on `kudu` to 2025.3.2 but it failed due to low root partition memory
  * cleaned up `/var/cache/apt/` re: nearly full `root` partition on `kudu`
    * started with 12.9 GB in 3537 items
    * ran `sudo apt autoclean`
    * resulted in 9.8 GB in 3345 items
    * flatpak cleanup:
        <!-- markdownlint-disable MD031 -->
        ```bash
        flatpak update --appstream
        flatpak update
        flatpak uninstall --unused\
        ```
        <!-- markdownlint-enable MD031 -->
    * deleted a bunch of old kernels with guidance from askubuntu
      (<https://askubuntu.com/questions/345588/what-is-the-safest-way-to-clean-up-boot-partition>)
        <!-- markdownlint-disable MD031 -->
        ```bash
        uname -r  # in-use kernel - **don't delete**
        dpkg --list 'linux-image*' | grep ^ii  # installed kernels
        sudo apt remove linux-image-VERSION  # remove all but in-use and previous kernels
        sudo apt autoremove  # remove pkgs associated w/ removed kernels
        ```
        <!-- markdownlint-enable MD031 -->



#### Wed 28-Jan-2026

##### SalishSeaCast

* logging stopped with forecast/28jan26 62.6% complete at 08:32:50
  * only processes running on `skookum` at ~10:30 are `collect_weather 18 2.5km` and `crop_gribs 18`
  * `watch_NEMO forecast` is still running on `arbutus`
  * restarted `log_aggregator`
    * got a 64.3% complete message in the log
    * forecast/28jan26 appears to be stalled at time step 19003605
    * `xios_server.exe` process is defunct
    * `stdout` says that ORTE lost communication with `nowcast2` node
    * recovery started at ~11:12:
      * killed `watch_NEMO forecast` processes on `arbutus`
      * moved `forecast/28jan26/` aside
      * deleted `runs/28jan26forecast_2026-01-28T081242.951037-0800/`
      * restarted run with `make_forcing_links arbutus ssh 2026-01-28`
  * `arbutus` status page says there was a network outage
* changed `run[enabled hosts][orcinus-nowcast-agrif][make forcing links]` config value to `False`
  and restarted `manager` on `skookum`
  * that stops the automation from trying to run `nowcast-agrif`
* recovered space on `/results/` by deleting pre-cropped continental HRDPS GRIB files:
  * deleted jan-dec 2025 files, at least ~135G/month, with `fd` commands like:
    <!-- markdownlint-disable MD031 -->
    ```bash
    fd --type f --glob "*_MSC_HRDPS_*_RLatLon0.0225_PT???H.grib2" \
      /results/forcing/atmospheric/continental2.5/GRIB/202501??/??/ -X rm
    ```
    <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* updated PyCharm to 2025.3.2 on `khawla`
  * issue PY-85114 whereby `PYTHONPATH` stopped being included in `sys.path` so imports from
    `salishsea_tools` fail has been resolved


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * reverted ugly work-around for issue introduced by PyCharm 2025.3.1 whereby it stopped including
    `PYTHONPATH` in `sys.path` so imports from `salishsea_tools` fail
    * see https://youtrack.jetbrains.com/projects/PY/issues/PY-85114/Project-root-and-source-roots-are-not-available-to-Jupyter-notebooks


##### Security Updates

* Squash-merged dependabot PR to update `pypdf` to 6.6.2 re: CVE-2026-24688
  infinite loop attack vulnerability
  * SalishSeaNowcast


##### SalishSeaNowcast

* updated milestone v25.2 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones
* pinned `supervisor>=4.3.0` to resolve `supervisor` `pkg_resources` API deprecation issue;
  PR#419 - squash-merged
  * updated `supervisor` in production env on `skookum`
* stopped preparation of `nowcast-agrif` runs on `orcinus`; PR#420 - squash-merged
  * changed `run[enabled hosts][orcinus-nowcast-agrif][make forcing links]` config value to `False`
  * deployed to `skookum`
* started work on removal of ECCC full domain GRIB files to `crop_gribs` to avoid storage bloat; PR#421
  * deployed branch to `skookum`


##### SalishSeaCmd

* updated milestone v25.4 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones


##### NEMO-Cmd

* updated milestone v25.3 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones


##### Minecraft

* 0.6s 3x3 Piston Door
  * https://www.youtube.com/watch?v=EAjJYuaUqWA



#### Thu 29-Jan-2026

##### SalishSeaCast

* confirmed that PR#421 re: removal of ECCC full domain GRIB files to `crop_gribs` to avoid storage
  bloat works
* recovered space on `/results/` by deleting pre-cropped continental HRDPS GRIB files:
  * deleted jan-2026 files
    <!-- markdownlint-disable MD031 -->
    ```bash
    fd --type f --glob "*_MSC_HRDPS_*_RLatLon0.0225_PT???H.grib2" \
      /results/forcing/atmospheric/continental2.5/GRIB/202601??/??/ -X rm
    ```
    <!-- markdownlint-enable MD031 -->
* confirmed that all ECCC full domain GRIB files have been deleted from the
  `/results/forcing/atmospheric/continental2.5/GRIB/` tree


##### SalishSeaNowcast

* squash-merged PR#421 to remove ECCC full domain GRIB files to `crop_gribs` to avoid storage bloat
  * deployed to `skookum`


##### NEMO-Cmd

* improved docs; PR#127 - squash-merged
  * fixed typos in README
  * remove all `conda activate` mentions from docs
  * fix docs re: change from temporary run directory names from UUID to run id concatenated to
    microsecond resolution timestamp
    * e.g. `/scratch/dlatorne/MEOPAR/runs/01mar23-11x32_2025-12-24T145433.665751-0800`
  * update `prepare` sub-command docs to make mentions of `hg` refer more generically to version control
  * update run description file docs re: references to `cedar` and `graham`
* released v26.1



#### Fri 30-Jan-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~09:50 due to 1 unprocessed file


##### Miscellaneous

* Birgit freed ~6T of `/project/` storage on `nibi`
  * started moving 2007 and 2008 hindcast files back from `/scratch/allen/nowcast-green.202111` to
    `/project/def-allen/SalishSea/nowcast-green.202111/`
* Viz webinar: "Plotting in Python with Plotly"
  * Alex
  * notes: https://folio.vastcloud.org/plotly-menu.html
  * on Alliance JupyterHub on vastcloud.org
  * `Dash` for interaction via callbacks
  * main pkg: `plotly`
    * support:
      * numpy
      * pandas
      * jupyter
      * nbformat for plotting inside notebooks
      * kaleido for plots to png
      * networkx
      * scikit-image for iso-surface example
  * renderers
    * browser - use in scripts
    * notebook
    * plotly_mimetype
    * automatic on local machine, have to set explicitly on JupyterHub
      * use "notebook" on JupyterHub
  * copy/paste from notes... (Introduction)
  * saving:
    * png `fig.write_image()`
      * intended for use in scripts
        * takes minutes
        * requires `kaleido` and some Chromium stuff
    * HTML with JS interactivity `fig.write_html()`
  * 2 interfaces:
    * original `plotly.graph_objs`
      * low level
    * `plotly.express`
      * built on `graph_objs`
      * easier
      * good for interactive exploration
      * limits:
        * multiple traces from different sources
        * limited marker properties support
        * very large datasets
    * you can create a plot with `express` then update date its properties via `graph_objs`
    * `px.data` provides some sample datasets
      * tips
      * gapminder
  * highly interactive
    * e.g. toggle visibility of data subsets from legend
    * sunburst, treemap categorical zooms
    * choropleth map heatmaps
  * animations save as self-contained HTML5
  * `graph_objs`
    * traces
    * traces are dicts
    * even more powerful animations than `express`
  * `Dash`
    * interactive data web applications
    * dash server monitors script that it is run from so that page updates when code changes
* started playing with `plotly` in `analysis-doug`
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi add --feature plotly-webinar python ipykernel
    pixi workspace environment add plotly-webinar --feature plotly-webinar --no-default-feature
    pixi add --feature plotly-webinar plotly
    pixi add --feature plotly-webinar numpy
    pixi add --feature plotly-webinar nbformat
    ```
    <!-- markdownlint-enable MD031 -->
  * VSCode notebook interface did not like me gradually adding packages
    * kernel restarts weren't effective and killing the kernel at the command line really messed
      things up
* played with plotting bathymetry using plotly in `analysis-doug/notebooks/plotly-nemo/` with a
  new Pixi env of the same name
  * plotly express has some understanding of xarray
  * interactivity is nice
  * fine control of image property is at least as fiddly as with matplotlib, just different



#### Sat 31-Jan-2026

##### SalishSeaCast

* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.18 m at 06:15 at Sandy Cove; 0 m/s SSW wind at Sandy Cove
* `archive_tarball` failed in `rsync` phase



## February
<!-- markdownlint-disable MD001 -->
#### Sun 1-Feb-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~09:50 due to 1 unprocessed file
* rsync-ed jan tarball and index to `nibi`
* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.10 m at 06:45 at Sandy Cove; 2 m/s SSW wind at Sandy Cove


##### analysis-doug

* rebased `pixi` branch on to `main` because it's not an experiment any more and deleted `pixi` branch


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * explored using `plotly` for processing and verification plots
    * see `analysis-doug/notebooks/plotly-nemo/SalishSeaCastFields.ipynb`
    * it's going to work!



### Week 6

#### Mon 2-Feb-2026

SportsCardiologyBC appt w/ Dr. Moulson

##### SalishSeaCast

* cleaned up from successful rsync of jan tarball and index to `nibi`


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * documented experiments using `plotly` for processing and verification
    plots in `analysis-doug/notebooks/plotly-nemo/SalishSeaCastFields.ipynb`
  * learned how to change figure template to sort of match dark themes in editors:
    * `fig.update_layout(template="plotly_dark")`
  * started adding plotly tile plotting code to verification notebook for row 25


##### ERDDAP

* UptimeRobot reported ERDDAP down at ~10:40
* recovery started at ~13:45
  * log ends at 10:36; too slow to load into VSCode
  * `tomcat` process exists
  * tried to stop and restart `tomcat` but that failed
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo su - tomcat
    /opt/apache-tomcat-10.1.40/bin/shutdown.sh
    # wait for down report from UptimeRobot
    /opt/apache-tomcat-10.1.40/bin/startup.sh
    ```
    <!-- markdownlint-enable MD031 -->
  * `/results/erddap/logs/` is behaving oddly; no `ls` or tab completion
  * opened helpdesk ticket



#### Tue 3-Feb-2026

Worked at ESB while Rita was at home

First SPARC session

##### Miscellaneous

* started helping Becca get NEMO running on `nibi`
  * went through building NEMO and NEMO configurations
* MOAD group mtg; see whiteboard


##### ERDDAP

* Henryk restarted NFS on `skookum` at ~09:10 and reported that `/results/` RAID was rebuilding
* `logs/` directory was still behaving badly at ~12:45
* email enquiries from:
  * Crystal Yuehao, grad student of Hal & Brian
  * Peter Thompson, post-doc at SFU
  * Taimaz Bahadory at ONC & Yayla Sezginer at CIOOS Pacific
* Henryk has to reboot `skookum` and rebuild `/results/` RAID offline
  * he reported that the RAID finished rebuilding as soon as the reboot was completed
  * `salish` also had to be rebooted to restore it's `/results/` mount


##### SalishSeaCast

* automation froze in various processes due to `/results/` issue
  * no `forecast2` or `nowcast` runs
  * no HRDPS files after 12Z forecast


##### Resilient-C

* got notification from UBC IT of migration from VMWare to OpenStack
  * must be completed before 30jun



#### Wed 4-Feb-2026

##### salishsea-site

* started website app via `supervisord`


##### ERDDAP

* started `tomcat`
  <!-- markdownlint-disable MD031 -->
  ```bash
  sudo su - tomcat
  /opt/apache-tomcat-10.1.40/bin/startup.sh
  ```
  <!-- markdownlint-enable MD031 -->
* 4 Datasets Failed To Load (in the last major LoadDatasets)
    ubcSSf3DuGridFields1h, ubcSSf3DvGridFields1h, ubcSSfSurfaceTracerFields1h,
    ubcSSfDepthAvgdCurrents1h, (end)
  Reasons for failing to load datasets:
  ubcSSf3DuGridFields1h: Cannot load from object array because "this.sourceAxisValues" is null
  ubcSSf3DvGridFields1h: Cannot load from object array because "this.sourceAxisValues" is null
  ubcSSfSurfaceTracerFields1h: Cannot load from object array because "this.sourceAxisValues" is null
  ubcSSfDepthAvgdCurrents1h: Cannot load from object array because "this.sourceAxisValues" is null
  * I'm not concerned now because those are all forecast datasets; the issues should resolved
    once backfilling of runs is completed
* immediate search traffic from 3 IPs that `dig` to Azure DNS
* set necessary higher limits for file system inotify instances and watches:
  <!-- markdownlint-disable MD031 -->
  ```bash
    sudo sysctl fs.inotify.max_user_instances=2048
    sudo sysctl fs.inotify.max_user_watches=196608
    sudo sysctl -p
  ```
  <!-- markdownlint-enable MD031 -->


##### SalishSeaCast

* started automation framework via `supervisord`
* started persistent dask cluster on `salish` in `tmux make_averaged_dataset` session
* recovery and backfilling:
  <!-- markdownlint-disable MD031 -->
  ```bash
  collect_weather 18 2.5km
  crop_gribs 18
  ```
  <!-- markdownlint-enable MD031 -->
  * used `fd` to confirm that `/SalishSeaCast/datamart/hrdps-continental/*/` are empty
  * checked status of forcing:
    * no GRIBs for `20260202/18` or after
    * no LiveOcean for 3feb onward
    * no river discharge for 2feb onward
    * no river turbidity for 3feb onward
    * no sshNeahBay water level for 1feb onward
    * no river obs for `/results/forcing/rivers/observations/` rivers for 2feb onward
    * no river obs for Capilano, Englishman, or Fraser rivers for 3feb onward
  <!-- markdownlint-disable MD031 -->
  ```bash
  crop_gribs 18 2026-02-02
  download_weather 18 2.5km 2026-02-02 --backfill
  mkdir /results/forcing/atmospheric/continental2.5/GRIB/20260203/
  crop_gribs 00 2026-02-03
  download_weather 00 2.5km 2026-02-03 --backfill
  crop_gribs 06 2026-02-03
  download_weather 06 2.5km 2026-02-03 --backfill
  ```
  <!-- markdownlint-enable MD031 -->
* `grib_to_netcdf forecast2` launched by automation failed because it tried to run for 4feb
  * that lets me skip yesterday's uninteresting forecast2 runs
* ECCC river obs for `/results/forcing/rivers/observations/` rivers skipped 2feb
  * backfilled with `bash collect_ECCC_river_data.sh 2026-02-02` and manual edits
  * no obs for Roberts Creek
  * deleted extra 2feb obs from Capilano, Englishman & Fraser files
* USGS river obs for `/results/forcing/rivers/observations/` rivers missing 2feb
  * backfilled with `bash collect_USGS_river_data.sh 2026-02-02`
  <!-- markdownlint-disable MD031 -->
  ```bash
  crop_gribs 12 2026-02-03
  download_weather 12 2.5km 2026-02-03 --backfill
  # wait for grib_to_netcdf nowcast+ to fail
  make_turbidity_file 2026-02-03
  download_live_ocean 2026-02-03
  make_runoff_file v202108 2026-02-03
  make_201702_runoff_file v202108 2026-02-03
  grib_to_netcdf nowcast+ 2026-02-03
  upload_forcing arbutus nowcast+ 2026-02-03
  upload_forcing robot.nibi nowcast+ 2026-02-03
  upload_forcing orcinus nowcast+ 2026-02-03
  upload_forcing optimum nowcast+ 2026-02-03
  # 3feb runs started
  crop_gribs 18 2026-02-03
  download_weather 18 2.5km 2026-02-03 --backfill
  crop_gribs 00 2026-02-04
  download_weather 00 2.5km 2026-02-04 --backfill
  # wait for 3feb runs to finish
  crop_gribs 06 2026-02-04
  download_weather 06 2.5km 2026-02-04 --backfill
  # wait for forecast2 runs to fail
  crop_gribs 12 2026-02-04
  download_weather 12 2.5km 2026-02-04 --backfill
  ```
  <!-- markdownlint-enable MD031 -->
* nowcast-blue/04feb26 failed on 1st time step, apparently in Jervis inlets
  * Susan and I are both baffled
  * after trying various things on `arbutus` we decided to run on `nibi` where it is easier to manipulate,
    but slower to run due to queuing
    * 03feb26 failed
      * it was using 03feb runoff file
* symlinked 02feb runoff file as 03feb on `arbutus` and launched blue with
  `make_forcing_links arbutus nowcast+`
  * successful runs


##### Miscellaneous

* continued helping Becca get NEMO running on `nibi`
  * went through `nibi-example.yaml` and launched a run


##### Security Updates

* Squash-merged `dependabot` PR to update `geopandas` to 1.1.2 re: CVE-2025-69662 re:
  SQL injection vulnerability
  * moad_tools
* Squash-merged `dependabot` PR to update `setup-pixi` to 0.9.4 re: feature & dependency updates
  * gha-workflows
* Squash-merged `dependabot` PRs to update `pip` to 26.0 re: CVE-2026-1703 re: path traversal vulnerability
  * FUN
  * SalishSeaCast/docs
  * NEMO_Nowcast
  * AtlantisCmd
  * MoaceanParcels
  * MOAD/docs
  * SalishSeaTools
  * cookiecutter-MOAD-pypkg
  * SOG-Bloomcast-Ensemble
  * salishsea-site
  * Reshapr
  * SalishSeaNowcast
  * NEMO-Cmd
  * moad_tools
  * SalishSeaCmd
  * cookiecutter-analysis-repo
  * gha-workflows
  * erddap-datasets
* Squash-merged `dependabot` PR to update `appleboy/sh-action` to 1.2.5 re: refactoring & docs updates
  * salishsea-site



#### Thu 5-Feb-2026

##### SalishSeaCast

* no obs for Skagit River


##### MOAD/docs

* updated `nbconvert` to 7.17.0 re: remote code execution vulnerability that dependabot warned about
  but didn't produce a pull request for


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * continued adding plotly tile plotting code to verification notebook for row 25
  * renamed tile rows 16-22 comparison notebook to tiles rows 16-24
  * started new comparison notebook for tiles rows 25-30 and switch to Plotly
  * added row 25
    * reviewed work needed with Susan
  * adjusted row 24 tiles 4 to 6
    * reviewed row 23 changes with Susan


##### Miscellaneous

* PO seminar: Cuiyi Fei, "The role of topography, land and sea surface temperature on quasi-stationary
  waves in Northern Hemisphere winter: insights from CAM6 simulations"



#### Fri 6-Feb-2026

##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * started reviewing row 25 work needed with Susan
    * discovered alignment problem with lons/lats


#### Sat 7-Feb-2026

Goofed off



#### Sun 8-Feb-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~09:50 due to 1 unprocessed file


##### SalishSeaCmd

* Added `sphinx-copybutton` extension to docs; PR#127 - squash-merged
  * `pixi add -f dev sphinx-copybutton`
  * `pixi add -f docs sphinx-copybutton`
  * added `sphinx_copybutton` to list of extensions in `conf.py`
  * checked all `code-block` directives to ensure consistent exclusion of shell prompts
  * fixed several directive formatting issues in docs
* updated dev docs; PR#128 - squash-merged
  * drop `NEMO-Cmd` cloning from dev docs
  * finish changing dev docs re: Pixi; e.g. `pixi run hatch...`
* fix docs re: change from temporary run directory names from UUID to run id concatenated to
  microsecond resolution timestamp; PR#129 - squash-merged
  * e.g. `/scratch/dlatorne/MEOPAR/runs/01mar23-11x32_2025-12-24T145433.665751-0800`
* released v26.1



### Week 7

#### Mon 9-Feb-2026

##### SalishSeaCast

* `upload_forcing` to `nibi` failed for `forecast2`, `nowcast+`, and `turbidity` due to auth failure
  * no mention of auth issues on status page, just a resolved scheduler issue
  * 2FA login via VSCode works fine
  * re-try of `upload_forcing` from `skookum` produces 2FA request, which fails
  * sent email to support
* send email to Michael re: failure of `get_vfpa_hadcp` since 3feb
  * he investigated and found that AIS messages were going to spam
  * he moved 508 messages from spam to inbox and added incoming address to contacts


##### SS-run-sets

* fixed restart paths to `/scratch/dlatorne/` in  example YAML files
* removed `NEMO-Cmd` from `vcs recording` section of example YAML files
* added example YAML file for `trillium`


##### Security Updates

* Squash-merged `dependabot` PRs to update `nbconvert` to 7.17.0 re: CVE-2025-53000 re:
  unauthorized code execution on Windows vulnerability
  * SOG-Bloomcast-Ensemble
  * ECget
  * MoaceanParcels
  * SalishSeaTools
  * SalishSeaCast/docs
  * erddap-datasets


##### SOG-Bloomcast-Ensemble

* cleaned up uncommitted changes in clone on `khawla`
  * fixed typo iin river flow data error message; PR#98 - squash-merged
  * quite logging noise from `matplotlib` by setting its logging level to warnings; PR#99 - squash-merged
  * pushed quick-fix for issue#73 re: change in layout of wateroffice.gc.ca web page table
* started changing to use Pixi for package & env mgmt; PR#100
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
    * failed when I asked it to add `[tool.pixi]` configuration to `pyproject.toml`
      * problem was `license-files = { paths = ["LICENSE"] }` instead of
        `license = { file = "LICENSE" }`
        in `[project]` table, but it took a long time to find because the Pixi error message wasn't
        explicit enough
  * clean up `.gitignore`
  * add `.gitattributes` to VCS
  * edited `envs/environment-dev.yaml` to get minimal packages in default environment
  * `pixi import envs/environment-dev.yaml --format conda-env`
    * that created tables for a feature called `bloomcast-dev`
    * had to edit `pyproject.toml` to get things set up for the `default` feature
    * `pixi add --pypi "SOG@git+https://github.com/SalishSeaCast/SOG.git"`
      to install SOGcommand from GitHub
      * had to set `tool.hatch.metadata.allow-direct-references` to `true`
      * had to move and reformat `sogcommand = { git = "https://github.com/SalishSeaCast/SOG.git" }`
  * `pixi install` created the env and the lock file
    * confirmed with `cd run && pixi run bloomcast --version`


##### Resilient-C

* Cameron Smithers of UBC IT contacted me re: migration to OpenStack



#### Tue 10-Feb-2026

Worked at ESB

##### Miscellaneous

* set up Markdown profile in VSCode on `kudu`
* Moad group mtg; see whiteboard
* updated PyCharm to 2025.3.2.1 on `kudu`


##### SOG-Bloomcast-Ensemble

* continued changing to use Pixi for package & env mgmt; PR#100
  * configured PyCharm:
    * `pixi add pixi-pycharm`
    * set `conda` executable to output of `pixi run 'echo $CONDA_PREFIX/libexec/conda'`
    * renamed interpreter in PyCharm UI to `bloomcast:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly`
    * `pixi workspace environment add test --feature test --solve-group default`
    * `pixi run -e test pytest` works
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
  * `pixi add --feature py314 python=3.14`
  * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * `pixi install` to ensure that lockfile is up to date with workspace
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`
  * added `docs` feature and env based on `environment-test.yaml` and `environment-dev.yaml`
    * `pixi add --feature docs sphinx=8.1.3 sphinx-rtd-theme=3.0.0`
    * `pixi add --feature docs --pypi commonmark recommonmark readthedocs-sphinx-ext`
    * `pixi workspace environment add docs --feature docs --solve-group default`
    * added docs build task:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
  * deleted `envs/environment-test.yaml`

##### SalishSeaCast

* ongoing failure of `get_vfpa_hadcp` since 3feb
  * Michael reported that messages are still going to spam despite the allowlist
  * he updated the collection script for the cronjob to make is scan both inbox and spam for messages



#### Wed 11-Feb-2026

##### SalishSeaCast

* `collect_weather 12 2.5km` was slow; finished at ~08:57


##### Security Updates

* Squash-merged `dependabot` PRs to update `cryptography` to 46.0.5 re: CVE-2026-26007 re:
  subgroup attack due to missing subgroup validation for sect curves vulnerability
  * cookiecutter-analysis-repo
  * cookiecutter-MOAD-pypkg
  * moad_tools
  * SalishSeaNowcast
  * NEMO_Nowcast
  * SalishSeaTools
  * FUN
  * salishsea-site
  * AtlantisCmd
  * Reshapr
  * NEMO-Cmd
  * SalishSeaCmd
  * cookiecutter-djl-pypkg
  * SOG-Bloomcast-Ensemble
* Squash-merged `dependabot` PRs to update `pillow` to 12.1.1 re: CVE-2026-25990 re:
  out-of-bounds write vulnerability
  * moad_tools
  * MoaceanParcels
  * SalishSeaTools
  * SalishSeaNowcast
  * Reshapr
  * SOG-Bloomcast
  * SOG-Bloomcast-Ensemble
* Squash-merged `dependabot` PRs to update `pip` to 26.0 re: CVE-2026-1703 re: path traversal vulnerability
  * SOG-Bloomcast
  * SOG-forcing
* Squash-merged dependabot PRs to update `virtualenv` to 20.36.1 re: CVE-2026-22702
  Time-of-Check-Time-of-Use (TOCTOU) race condition symlink attack vulnerability
  * SOG


##### SOG-Bloomcast-Ensemble

* continued changing to use Pixi for package & env mgmt; PR#100
  * added `dev` feature and env based on `environment-dev.yaml`
    * For coding style, repo QA, and pkg management
    * `pixi add --feature dev black hatch pre-commit`
    * For `requirements.txt` file maintenance (until dependabot supports pixi.lock files)
    * `pixi add --feature dev pip`
    * For unit tests
    * `pixi add --feature dev pytest pytest-cov pytest-randomly`
    * For documentation
    * `pixi add --feature dev sphinx=8.1.3 sphinx-rtd-theme=3.0.0`
    * For capturing email messages during testing
    * `pixi add --feature dev aiosmtpd`
    * `pixi workspace environment add dev --feature dev --solve-group default`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
  * removed `bloomcast` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-dev.yaml`
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt via`pip list`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`



#### Thu 12-Feb-2026

##### Resilient-C

* continued email conversation re: migration to OpenStack w/ Cameron
  * may need to do an OS upgrade from 18.04.6 LTS to qualify for UBC IT to migrate the VM
  * need to install `Crowdstrike` for UBC IT to migrate the VM
* update OS packages


##### Miscellaneous

* UBC-IOS modeling mtg: Jose on his bacteria loop work
* Phys Ocgy seminar: Ocean Sciences posters


##### SOG-Bloomcast-Ensemble

* continued changing to use Pixi for package & env mgmt; PR#100 - squash-merged
  * updated deployment docs to use Pixi
  * changed `cronjob.sh` to use `pixi run`
* security updates for `pillow` & `cryptography`; see 11feb


##### 2026 Bloomcast

* Prep on `khawla`:
  * changed SOG-Bloomcast-Ensemble package to use Pixi
  * confirmed that SOG clone is up to date
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir run/2025
    cp run/2026_bloomcast_infile.yaml run/2026_bloomcast_infile.yaml
    mv run/2025_bloomcast_infile.yaml run/2025/
    mkdir -p run/timeseries run/profiles
    ```
    <!-- markdownlint-enable MD031 -->
  * committed archive of 2024 SOG YAML infile; PR#105
  * edit run/2026_bloomcast_infile.yaml
    * `initial_conditions[init_datetime]`
    * `end_datetime`
    * `timeseries_results[*]`
    * `profiles_results[*_file]`
    * `profiles_results[hoffmueller_start_year]`
    * `profiles_results[hoffmueller_end_year]`
  * edit run/config/yaml
    * `ensemble[base_infile]`
  * successfully tested run prep w/ SOG runs and publish to web disabled with
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi run -e dev python -m aiosmtpd -n -l localhost:1025
    # in a separate terminal session:
    cd run
    pixi run bloomcast ensemble -v config.yaml --debug
    ```
    <!-- markdownlint-enable MD031 -->
    * ends with:
      <!-- markdownlint-disable MD031 -->
      ```text
      INFO:bloomcast.ensemble:Skipped running SOG
      ERROR:bloomcast:[Errno 2] No such file or directory: 'timeseries/std_bio_2026_bloomcast.out_8081'
      ```
      <!-- markdownlint-enable MD031 -->
  * committed run/2026_bloomcast_infile.yaml and run/config.yaml; PR#105 - squash-merged
* Setup on `salish`:
  * updated SOG-Bloomcast-Ensemble clone
  * `pixi install`
  * runs dir: /data/dlatorne/SOG-projects/SOG-Bloomcast-Ensemble/run
  * archived 2025_bloomcast* files in run/2025/
  * archived Englishman_flow Fraser_flow Sandheads_wind in run/2025/
  * archived YVR_* in run/2025/
  * archived last year's `bloom_date_evolution.log` and `bloomcast.log` in run/2025/
  * had to fiddle with `SOG` package spec to get it pinned at 55af3c2 to avoid error from Ben's post
    7-Apr-2014 commits
    `pixi remove sogcommand`
    `pixi add --pypi SOGcommand --git https://github.com/SalishSeaCast/SOG.git --rev 55af3c26752595ebc970ec3e20a632a86e96fa50`
  * test run failed
    <!-- markdownlint-disable MD031 MD013 -->
    ```text
    ERROR:bloomcast:cannot access local variable 'low_nitrate_day_1' where it is not associated with a value
    Traceback (most recent call last):
      File "/data/dlatorne/SOG-projects/SOG-Bloomcast-Ensemble/.pixi/envs/default/lib/python3.14/site-packages/cliff/app.py", line 455, in run_subcommand
        result = cmd.run(parsed_args)
      File "/data/dlatorne/SOG-projects/SOG-Bloomcast-Ensemble/.pixi/envs/default/lib/python3.14/site-packages/cliff/command.py", line 196, in run
        return_code = self.take_action(parsed_args) or 0
                      ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
      File "/data/dlatorne/SOG-projects/SOG-Bloomcast-Ensemble/bloomcast/ensemble.py", line 139, in take_action
        prediction, bloom_dates = self._calc_bloom_dates()
                                  ~~~~~~~~~~~~~~~~~~~~~~^^
      File "/data/dlatorne/SOG-projects/SOG-Bloomcast-Ensemble/bloomcast/ensemble.py", line 269, in _calc_bloom_dates
        first_low_nitrate_days = bloomcast.find_low_nitrate_days(
            self.nitrate, bloomcast.NITRATE_HALF_SATURATION_CONCENTRATION
        )
      File "/data/dlatorne/SOG-projects/SOG-Bloomcast-Ensemble/bloomcast/bloomcast.py", line 774, in find_low_nitrate_days
        first_low_nitrate_days[member] = (low_nitrate_day_1, low_nitrate_day_2)
                                          ^^^^^^^^^^^^^^^^^
    UnboundLocalError: cannot access local variable 'low_nitrate_day_1' where it is not associated with a value
    ```
    <!-- markdownlint-enable MD031 MD013 -->



#### Fri 13-Feb-2026

##### SalishSeaCast

* tried to backfill 2nd Narrows HADCP dataset via `get_vfpa_hadcp`:
  * 18jan failed due to no files
  * 19jan failed due to no 00Z file
  * 20-31jan succeeded
  * 01-08feb succeeded
  * `ping_erddap VFPA-HADCP`
  * copied Michael's updated `collect_aisdata_via_imap_v3.py` into `/opp/observations/AISDATA/`
    * ran it manually and got fields for 09-12feb and part of 13feb
  * 09-12feb succeeded
  * updated Michael's `crontab` to use v3 script
  * checked for 13feb 19Z file


##### 2026 Bloomcast

* continued setup on `salish`:
  * debugged test run failure; issue#106, PR#
    * SOG runs appear to be failing



#### Sat 14-Feb-2026

##### Miscellaneous

* continued setting up MacBook Air
  * Pixi
    * global install of `git` and terminal tools
  * ssh agent and git commit signing in 1password
  * ssh keys and config



#### Sun 15-Feb-2026

##### 2026 Bloomcast

* continued setup on `salish`:
  * debugged test run failure; issue#106
    * Susan helped but couldn't find anything
    * ran a single run with:
      <!-- markdownlint-disable MD031 -->
      ```bash
      pixi run SOG run ../../SOG-code/SOG 2026_bloomcast_infile.yaml \
        -e 2026_bloomcast_infile_8081.yaml -o foo.out --watch
      ```
      <!-- markdownlint-enable MD031 -->
    * Susan found that `SOG-code/forcing.f90 leapyear()` was failing because we are beyond 2025
      and it's error message was not being output because it was being written to `stderr`
      * added leapyear calculations for more years
  * test run was successful
    * bloom predictions:
        <!-- markdownlint-disable MD031 -->
        ```text
        INFO:bloomcast.ensemble:Predicted earliest bloom date is 2026-03-04
        INFO:bloomcast.ensemble:Earliest bloom date is based on forcing from 2004/2005
        INFO:bloomcast.ensemble:Predicted early bound bloom date is 2026-03-08
        INFO:bloomcast.ensemble:Early bound bloom date is based on forcing from 2000/2001
        INFO:bloomcast.ensemble:Predicted median bloom date is 2026-03-20
        INFO:bloomcast.ensemble:Median bloom date is based on forcing from 1989/1990
        INFO:bloomcast.ensemble:Predicted late bound bloom date is 2026-04-07
        INFO:bloomcast.ensemble:Late bound bloom date is based on forcing from 2008/2009
        INFO:bloomcast.ensemble:Predicted latest bloom date is 2026-04-14
        INFO:bloomcast.ensemble:Latest bloom date is based on forcing from 1998/1999
        ```
        <!-- markdownlint-enable MD031 -->
    * confirmed web page updated as expected



### Week 8

#### Mon 16-Feb-2026

**Statutory Holiday** - Family Day

##### SalishSeaCast

* storm surge alert for Strait of Georgia for tomorrow morning
  * 5.05 m at 06:15 at Sandy Cove; 1 m/s S wind at Sandy Cove


##### 2026 Bloomcast

* continued setup on `salish`:
  * ran `bloomcast ensemble ...` manually
  * enabled cron job to run at 09:30 daily



#### Tue 17-Feb-2026

##### 2026 Bloomcast

* continued setup on `salish`:
  * cron job failed due to "pixi: command not found"
    * changed to use `pixi run -m ...`
    * successfully ran cron job script manually


##### Miscellaneous

* MOAD group mtg; see whiteboard
* investigated `sphinx-copybutton` more re: excluding command output from copying


##### SalishSeaCmd

* started work on improving `sphinx-copybutton` support in docs; PR#131
  * Replaced `code-block:: bash` with `code-block:: console` in documentation files.
  * Added `$` prompt to command examples to align with standard usage.
  * Configured the `sphinx_copybutton` extension with the following improvements:
    * Set a regex for the prompt text.
    * Ensured it respects bash line continuation characters.
    * Introduced a `no-copybutton` class to suppress the copy button where needed.



#### Wed 18-Feb-2026

##### 2026 Bloomcast

* continued setup on `salish`:
  * cron job failed due to "pixi: command not found"
    * changed `pixi` ro `/home/dlatorne/.pixi/bin/pixi`
    * successfully ran cron job script manually


##### Miscellaneous

* filed expense claim for PyCascades 2026 conference registration against PD fund


##### SalishSeaCmd

* finished improving `sphinx-copybutton` support in docs; PR#131 - squash-merged



#### Thu 19-Feb-2026

Vancouver to Glasgow

##### SalishSeaCast

* `upload_forcing robot.nibi` started working again
  * got an email from Mark Hahn advising of the fix
  * backfilled `nowcast+` and `turbidity` since 9feb


##### 2026 Bloomcast

* cron job ran successfully



#### Fri 20-Feb-2026

Arrived in Glasgow



#### Sat 21-Feb-2026

Glasgow

* explored Zwift locations
* lunch at Unalome
* watched Cycling Canada eSports championships


#### Sun 22-Feb-2026

Glasgow

* walked through Strathclyde campus to cathedral and necropolis,
  then to the river and back to the hotel along it
* dinner with MOAD group at The Duke's Umbrella



### Week 9

#### Mon 23-Feb-2026

Glasgow

* walked to Kelvinbridge Park and back
* dinner with downscaling session group at Radisson Red

##### Security Updates

* Squash-merged `dependabot` PR to update `pypdf` to 6.7.1 re: multiple long runtime or infinity loop
  vulnerabilities
  * SalishSeaNowcast


##### Miscellaneous

* had to `pixi global install make` on MacBook to be able to build `NEMO-Cmd` docs
  * same reasoning as installing `git` that way rather than installing Xcode components


##### NEMO-Cmd

* discovered that I need to add `osx-64` platform for Pixi to install dev env on my MacBook
  * also added `win-64` platform for completeness
  * PR#130
* started adding `sphinx-copybutton` support in docs; PR#131
  * `pixi add -f dev sphinx-copybutton`
  * `pixi add -f docs sphinx-copybutton`
  * `pixi run -e dev update-reqs`
  * added `sphinx_copybutton` to list of extensions in `conf.py`



#### Tue 24-Feb-2026

Glasgow

* walked to Ottoman Coffeehouse and back
* dinner at Glaschu with Julie, Alex H-D, and Laurent

##### NEMO-Cmd

* finished adding `sphinx-copybutton` support in docs; PR#131
  * Configured the `sphinx_copybutton` extension with the following improvements:
    * Set a regex for the prompt text.
    * Ensured it respects bash line continuation characters.
    * Introduced a `no-copybutton` class to suppress the copy button where needed.
  * Replaced `code-block:: bash` with `code-block:: console` in documentation files.
  * Added `$` prompt to command examples to align with standard usage.


##### MOAD/docs

* started adding `sphinx-copybutton` support in docs; PR#65
  * `pixi add sphinx-copybutton`
  * `pixi run update-reqs`
  * added `sphinx_copybutton` to list of extensions in `conf.py`
  * Configured the `sphinx_copybutton` extension with the following improvements:
    * Set a regex for the prompt text.
    * Ensured it respects bash line continuation characters.
    * Introduced a `no-copybutton` class to suppress the copy button where needed.
  * started replacing `code-block:: bash` with `code-block:: console` in documentation files.



#### Wed 25-Feb-2026

Glasgow

* dinner at Margot

##### MOAD/docs

* finished adding `sphinx-copybutton` support in docs; PR#65
  * finished replacing `code-block:: bash` with `code-block:: console` in documentation files.
  * changed `code-block:: text` to `code-block:: output` and added `no-copybutton` class
    for blocks of output (as opposed to text content that might be copied/pasted)



#### Thu 26-Feb-2026

Glasgow

* walk and subway to Georges Mewes cheese shop
* chateaubriand dinner at Meat Joint


##### NEMO-Cmd

* researched deprecation of `namespace` arg in `cliff.CommandManager` re: issue#122
  * discovered that the deprecation is being reverted in the next release of `cliff` (4.13.2)
    because it is too disruptive
  * closed issue#122


##### SalishSeaCmd

* closed issue#122 re: deprecation of `namespace` arg in `cliff.CommandManager`
  * deprecation is being reverted in the next release of `cliff` (4.13.2) because it is too disruptive


##### Security Updates

* Squash-merged `dependabot` PR to update `pypdf` to 6.7.2 re: yet another infinity loop
  vulnerability
  * SalishSeaNowcast


##### Miscellaneous

* cleaned up a bunch of outdated pull requests


##### MOAD/docs

* developed a Pixi workflow for analysis repo creation:
  * created empty `SalishSeaCast/analysis-pixi` repo on GitHub
    * cloned it to `~/Documents/MOAD/`
  * ran `cookiecutter` in temporary Pixi workspace with:
    * `pixi exec cookiecutter -f gh:UBC-MOAD/cookiecutter-analysis-repo`
  * cleaned up the temporary Pixi workspace with:
    * `pixi clean cache --exec`
  * worked like a charm!!
* used `analysis-pixi` to develop a workflow to convert a conda environment analysis repo to a
  Pixi-based one
  * `cd ~/Documents/MOAD/analysis-pixi/`
  * `pixi init --import notebooks/environment.yaml`
  * `pixi workspace platform add linux-64 osx-64 win-64`
  * tried `pixi add --git https://github.com/SalishSeaCast/tools.git --subdir SalishSeaTools SalishSeaTools`
    * have to add `preview = ["pixi-build"]` to `[workspace]` to use that
    * failed because `SalishSeaTools` isn't yet a Pixi project
  * tried
    `pixi add --git https://github.com/SalishSeaCast/tools.git --pypi --subdir SalishSeaTools SalishSeaTools`
    * worked



#### Fri 27-Feb-2026

Glasgow

* dinner at Gamba with Amy

##### SalishSeaCast

* `crop_gribs 00 2026-02-26` timed out with 1 file unprocessed
* `collect_weather 00 2.5km 2026-02-26` didn't finish until 10:33 (~12 late)
* `crop_gribs 06 2026-02-26` timed out with 528 files unprocessed
* recovery started at ~02:30 Pacific (~10:30 UTC):
  <!-- markdownlint-disable MD031 -->
  ```bash
  # kill collect_weather 06 2.5km 2026-02-26
  crop_gribs 00 2026-02-26 --var SPFH_AGL-2m --var-hour 6
  crop_gribs 06 2026-02-26
  collect_weather 06 2.5km --backfill 2026-02-26
  # kill collect_weather 12 2.5km 2026-02-27
  # kill crop_gribs 12 2026-02-27
  # grib_to_netcdf forecast2 failed due to wrong date
  # skip 2026-02-26 forecast2 runs
  crop_gribs 12 2026-02-26
  collect_weather 12 2.5km --backfill 2026-02-26
  # kill collect_weather 18 2.5km 2026-02-27
  # kill crop_gribs 18 2026-02-27
  # kill download_live_ocean 2026-02-27
  grib_to_netcdf 2026-02-26 nowcast+
  download_live_ocean 2026-02-26
  upload_forcing arbutus nowcast+ 2026-02-26
  # runoff files were symlinked to 24feb
  make_runoff_file v202108 --data-date 2026-02-25
  make_201702_runoff_file --run-date 2026-02-26
  upload_forcing orcinus nowcast+ 2026-02-26
  upload_forcing optimum nowcast+ 2026-02-26
  upload_forcing robot.nibi nowcast+ 2026-02-26
  get_onc_ctd SEVIP 2026-02-25
  get_onc_ctd SCVIP 2026-02-25
  get_onc_ferry TWDP 2026-02-25
  get_vfpa_hadcp 2026-02-25
  crop_gribs 18 2026-02-26
  collect_weather 18 2.5km --backfill
  # kill collect_weather 00 2.5km 2026-02-27
  # kill crop_gribs 00 2026-02-27
  # kill download_weather 12 1km
  crop_gribs 00 2026-02-27
  collect_weather 00 2.5km --backfill 2026-02-27
  # kill collect_weather 06 2.5km 2026-02-27
  # kill crop_gribs 06 2026-02-27
  # wait for 2026-02-26 nowcast runs to finish
  crop_gribs 06 2026-02-27
  collect_weather 06 2.5km --backfill 2026-02-27
  # make_runoff_file failed with TypeError
    # due to duplicated dates, I think
      # ran collect_river_data for 25frb via scripts
      # manually edited flow files to correct date order and remove duplicate lines
  make_runoff_file v202108 2026-02-25
  make_runoff_file v202108 2026-02-26
  ```
  <!-- markdownlint-enable MD031 -->



#### Sat 28-Feb-2026

Glasgow to Vancouver

##### SalishSeaCast

* `archive_tarball 2026-feb` failed due to error code 255 from `rsync`
  * key file name on `skookum` contained `graham` instead of `nibi`
  * started manual `rsync` in `tmux` session



## March
<!-- markdownlint-disable MD001 -->
#### Sun 1-Mar-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* started manual `rsync` for feb26 tarball in `tmux` session


##### Minecraft

* checked mods, etc. for releases compatible with 1.21.11:
  * sodium: yes
  * lithium: yes
  * iris: yes
  * entity model features: yes
  * entity texture features: yes
  * fresh animations: yes
  * malilib: yes
  * minihud: yes
  * tweakeroo: yes
* stopped server
* did lizzy-smelt backup
* updated OS packages and auto-removed outdated packages
* rebooted
* set up 1.21.11 server
  <!-- markdownlint-disable MD031 -->
  ```bash
  mkdir ~/Games/MinecraftFabric1.21.11Server
  cd ~/Games/MinecraftFabric1.21.11Server
  curl -OJ https://meta.fabricmc.net/v2/versions/loader/1.21.11/0.18.4/1.1.1/server/jar
  pushd ~/Games/MinecraftFabric1.21.10Server
  cp banned-* eula.txt ops.json whitelist.json start.sh ../MinecraftFabric1.21.11Server/
  popd
  ```
  <!-- markdownlint-enable MD031 -->
  * edited `start.sh` to:
  <!-- markdownlint-disable MD031 -->
    ```bash
    #!/usr/bin/env bash
    java -Xmx2G -jar fabric-server-mc.1.21.11-loader.0.18.4-launcher.1.1.1.jar nogui
    ```
  <!-- markdownlint-enable MD031 -->
* launched and stopped server to create instance directories and files
  <!-- markdownlint-disable MD031 -->
  ```bash
  ./start.sh
    ...
  /stop
  ```
  <!-- markdownlint-enable MD031 -->
* edited `server.properties` to sync with 1.21.10 settings
* installed mods, and rsync-ed `1-20-1-25jul23` world tree:
<!-- markdownlint-disable MD031 -->
```bash
cd ~/Games/MinecraftFabric1.21.11Server/mods/
curl -LO https://github.com/CaffeineMC/lithium/releases/download/mc1.21.11-0.21.3/lithium-fabric-0.21.3+mc1.21.11.jar
cd ~/Games/MinecraftFabric1.21.11Server
rsync -av ../MinecraftFabric1.21.10Server/1-20-1-25jul23 ./
```
<!-- markdownlint-enable MD031 -->
* downloaded and unzipped on `khawla` VanillaTweaks double shulker shells v1.3.15 datapack
  * rsync-ed it to `Games/MinecraftFabric1.21.11Server/1-20-1-25jul23/datapacks/` and removed v1.13.11
* launched server in `tmux`
<!-- markdownlint-disable MD031 -->
```bash
tmux new -n minecraft-server
./start.sh
```
<!-- markdownlint-enable MD031 -->
* set up 1.21.11 client instance in MultiMC
  * created instance
  * installed fabric 0.18.4
  * downloaded and installed loader mods:
    * sodium-fabric-0.8.6+mc1.21.11.jar
    * lithium-fabric-0.21.3+mc1.21.11.jar
    * malilib-fabric-1.21.11-0.27.6.jar
    * minihud-fabric-1.21.11-0.38.3.jar
    * tweakeroo-fabric-1.21.11-0.27.5.jar
    * iris-fabric-1.10.6+mc1.21.11.jar
    * entity_model_features_1.21.11-fabric-3.0.12.jar
    * entity_texture_features_1.21.11-fabric-7.0.9.jar
  * downloaded and installed resource pack:
    * FreshAnimations_v1.10.4.zip
  * selected Java: `/usr/lib/jvm/java-21-openjdk-amd64/bin/java`
  * started and stopped client instance to populate `config/`
  * copied `minihud.json` and `tweakeroo.json` from 1.21.10 instance `config/`
  * installed Vanilla Tweaks resource packs:
    * iron bars fix is not required after 1.21.5
    * no changes in lower shield and redstone devices packs, so re-used the ones from 1.21.10



### Week 10

#### Mon 2-Mar-2026

##### SalishSeaCast

* manual `rsync` for feb26 tarball in `tmux` session finished successfully
* `crop_gribs 00` failed with `FileNotFoundError` in observer startup due to no directory to watch
  despite race condition mitigation code
  * rare issue that last occurred on 8-Jun-2024
  * did not affect `forecast2` runs
  * caused `grib_to_netcdf nowcast+` to fail
  * recovery started at ~09:15
    <!-- markdownlint-disable MD031 -->
    ```bash
    crop_gribs 00 --backfill
    grib_to_netcdf nowcast+
    upload_forcing arbutus nowcast+
    upload_forcing optimum nowcast+
    upload_forcing orcinus nowcast+
    upload_forcing robot.nibi nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
    * `nowcast-blue` run started at 09:52


##### Security Updates

* Squash-merged `dependabot` PR to update `pypdf` to 6.7.4 re: memory exhaustion
  vulnerability
  * SalishSeaNowcast


##### Minecraft

* started game and adjusted UI:
  * FOV: 80
  * Video:
    * GUI Scale: 2x
    * Clouds: Fancy
    * See-through Leaves: On
  * enabled resource packs
  * Music & Sound:
    * Music: 50%
    * Closed Captions: on
    * Directional Audio: on
    * show Music Toast: Pause Menu and Toast
  * Optional Telemetry Data
  * F3-h to enable advanced tooltips
  * confirmed `/gamerule pvp false`



#### Tue 3-Mar-2026

Work at ESB while Rita is at home

##### Miscellaneous

* MOAD group mtg; see whiteboard


##### PythonNotes

* started change to use Pixi for dependencies and environment management; PR#5
  * `pixi init --import environment.yaml`
  * `pixi workspace platform add linux-64 osx-64 win-64`
  * edited `pixi.toml`:
    * changed `authors` to:
      "UBC EOAS MOAD Group <https://github.com/UBC-MOAD/docs/blob/main/CONTRIBUTORS.rst>"
    * dropped `version`
  * moved Pixi environments additions to `.gitignore`
  * updated `README` re: change to Pixi



#### Wed 4-Mar-2026

Baseline imaging for MIBI stress test


##### Security Updates

* Squash-merged `dependabot` PR to update `pypdf` to 6.7.5 re: long runtime
  vulnerability
  * SalishSeaNowcast


#### SoPO



#### Thu 5-Mar-2026

MIBI stress test and imaging

Head cold symptoms started

##### SoPO

* Susan had side-channel communications with someone from ONC that revealed that there is TWDP
  ferry data for early 2025 that was not available when our worker ran



#### Fri 6-Mar-2026

Sick leave - head cold

##### SalishSeaCast

* backfilled ONC TWDP ferry data from 16nov24 to 21jan25


##### Miscellaneous

* started setting up more VSCode profiles on `khawla`, similar to what I have on my MacBook
* updated PyCharm to 2025.3.3 on `khawla`
* updated `ocean` ssh config to drop decommissioned Alliance HPC clusters and update `robot.nibi`
  key file name


##### SalishSeaNowcast

* investigated CI test failure in `test_crop_gribs.TestHandleStalledObserver.test_file_not_found()`
  * can't reproduce in dev env on `khawla`
    * confirmed that dev versions of `httpx` and `httpcore` are the same as in CI
    * updated dev `xarray` to match CI; still works
    * updated `pytest` and `pytest-httpx` to match CI still works
  * re-ran CI and got no failure; so it was an intermittent GitHub issue ☹️



#### Sat 7-Mar-2026

Nose less runny

Goofed off



#### Sun 8-Mar-2026

Still some head cold symptoms

Goofed off



### Week 11

#### Mon 9-Mar-2026

##### Miscellaneous

* mtg w/ Susan & Marysa re: Python on `fir` for atsci model analysis


##### PythonNotes

* continued change to use Pixi for dependencies and environment management; PR#5
  * `pixi add --feature pkgs-envs python jupyter jupyterlab_rise`
  * `pixi workspace environment add -f pkgs-envs --no-default-feature pks-envs`
  * `pixi install -e pkgs-envs`
  * `pixi run -e pkgs-envs jupyter lab pkgs-envs/PythonPkgsEnvsSlides-2023.ipynb`
* started writing 2026 version of pkgs & envs notebook/slides



#### Tue 3-Mar-2026

Work at ESB

Snowfall started mid-morning

##### 2026 Bloomcast

* bloom date jumped to 5mar
  * salinity <16 PSU through most of Feb


##### Miscellaneous

* MOAD group mtg; see whiteboard
* ran `gha-workflows` check


##### Security Updates

* Squash-merged `pre-commit` PRs to update `black` to 26.3.0 re: style updates & bug fixes
  * NEMO_Nowcast
  * salishsea-site
  * erddap-datasets
  * SalishSeaTools
  * gha-workflows
  * MoaceanParcels
  * cookiecutter-MOAD-pypkg
  * SalishSeaCmd
  * SOG-Bloomcast-Ensemble
  * SalishSeaNowcast
  * Reshapr
  * moad_tools
  * NEMO-Cmd
  * AtlantisCmd


##### PythonNotes

* continued writing 2026 version of pkgs & envs notebook/slides



#### Wed 11-Mar-2026


##### SalishSeaCast

* no river discharge obs for SnohomishMonroe


##### Security Updates

* Squash-merged `dependabot` PR to update `pypdf` to 6.8.0 re: memory exhaustion
  vulnerability
  * SalishSeaNowcast
* researched `jaraco.context` vulnerability
  * v6.1.1 that resolves the issue is available, but `dependabot` con't seem to find it
  * affected repositories:
    * SalishSeaNowcast - fixed
    * salishsea-site - fixed
    * SalishSeaCast/tools - fixed
    * moad_tools - fixed
    * Reshapr - fixed
    * FUN - fixed
    * NEMO_Nowcast - fixed
    * AtlantisCmd - fixed
* `MoaceanParcels` has `dependabot` failures for `h2` and `jupyter_core` packages
* Squash-merged `dependabot` PR to update `tornado` to 6.5.5 re: cookie value injection
  vulnerability
  * SalishSeaNowcast
  * SalishSeaCast/tools
  * moad_tools
  * Reshapr
  * MoaceanParcels
  * ECget
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs
  * MOAD/docs


##### salishsea-site

* pin `supervisor>=4.3.0` to resolve `supervisor` `pkg_resources` API deprecation issue; PR#151 - squash-merged
  * updated production env on `skookum` and restarted app
    * that also resolved the `jaraco.context` issue


##### Miscellaneous

* Sharcnet webinar: Mark Hahn, Know your cluster: ways that national systems vary in performance
  * extremely technical (unsurprisingly for Mark)
  * `nibi` has Intel Xeon (newer fab generation than AMDs), largest L3 caches
  * `rorqual` has AMD 9645
  * `fir` has AMD 9655
  * `trillium` has AMD 9655, highest base & max clock speeds
  * all chiplet-based
  * `nibi` Intel micro-architecture is flatter than AMD
  * memory:
    * `nibi`: 6.4 GB/s per core, fastest STREAM benchmark
    * `fir` & `trillium` lower and similar STREAM
    * `rorqual` slowest STREAM
  * interconnect:
    * InfiniBand is largely unchanged
    * Ethernet latency is 8-9 us vs. 2 us for InfiniBand
    * weak preference for same switch in SLURM, but use directive to ensure
  * storage:
    * node-local:
      * `rorqual` has fastest local disk for streaming large files
      * `trillium` has none
      * each site has different local file system type: `nibi` has ext4
    * shared:
      * VAST on `nibi` & `trillium`, latter is faster
      * Luster on `fir` & `rorqual`
      * `fir` home seems to have a lot of lag, scratch is very fast
      * `nibi` performance is best when using whole node


##### SalishSeaNowcast

* updated dev env on `khawla`
  * fixed `jaraco.context` issue; PR#433 - squash-merged
  * surface 2 test failures due to noisy logging of an updated package
    * I've seen at least 1 in GHA
      * `test_crop_gribs.TestHandleStalledObserver.test_file_not_found()`
        * fixed by more robust log record indexing in assertions
      * `test_get_vfpa_hadcp.TestGetVFPA_HADCP.test_log_messages()`
        * fixed by filtering `caplog.records`


##### SalishSeaTools

* updated dev env on `khawla`
  * fixed `jaraco.context` issue
  * pinned `pandas<3.0.0` to avoid new failing tests


##### moad_tools

* updated dev env on `khawla`
  * fixed `jaraco.context` issue
  * tests pass with `pandas=3.0.1`


##### Reshapr

* gave up waiting for Jose to review `nibi` support docs and merged PR#169
* updated dev env on `khawla`
  * fixed `jaraco.context` issue


##### FUN

* updated dev env on `khawla`
  * fixed `jaraco.context` issue


##### NEMO-Nowcast

* updated dev env on `khawla`
  * fixed `jaraco.context` issue


##### AtlantisCmd

* updated dev env on `khawla`
  * fixed `jaraco.context` issue


##### MoaceanParcels

* updated dev env on `khawla`
  * fixed `jupyter_core` & `h2` issues



#### Thu 12-Mar-2026

##### Miscellaneous

* add comments to PyCharm issue PY-79041 re: adding native Pixi support
* UBC/IOS model collab mtg:
  * highlights and discussion of OCean Sciences
* Phys Ocgy seminar:
  * Tyler De Jong, Squamish Estuary obs & modeling


##### NEMO_Nowcast

* updated milestone v25.3 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones
* started changing to use Pixi for package & env mgmt; PR#93
  * edit `pyproject.toml` to prepare:
    * change `license-files = { paths = ["LICENSE"] }` to `license-files = [ "LICENSE" ]`
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
    * I was surprised to get `default`, `docs`, and `tests` environments
      * I think latter 2 were caused by the presence of `project.optional-dependencies`
  * `pixi workspace platform add linux-64 osx-64 win-64`
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes` to VCS


#### Fri 13-Mar-2026

##### Security Updates

* Squash-merged `dependabot` PR to update `tornado` to 6.5.5 re: cookie value injection & too many
  multipart parts vulnerabilities
  * SOG-Bloomcast
  * erddap-datasets
* Squash-merged `dependabot` PRs to update `black` to 26.3.1 re: arbitrary file writes vulnerability
  * cookiecutter-MOAD-pypkg
  * gha-workflows
  * AtlantisCmd
  * SOG-Bloomcast-Ensemble
  * MoaceanParcels
  * NEMO-Cmd
  * SalishSeaCmd
  * Reshapr
  * FUN
  * SalishSeaNowcast
  * SalishSeaTools
  * salishsea-site
  * moad_tools
  * NEMO_Nowcast


##### Miscellaneous

* email from Parker about cert chain change on wateroffice.ec.gc.ca
  * no effect for us
  * perhaps he got hit due to OS older than 22.04?


##### 2026 Bloomcast

* Susan tracked the bloom date jump on Tuesday to an anomalous jump that appeared in the Englishman
  River discharge in February
  * it's there on the webpage today, but absent from the discharges we collected from datamart
  * it appears that the values that feed the webpage got updated after the fact because SOG was okay
    (like the datamart obs) during the period that is now wonky


##### NEMO_Nowcast

* continued changing to use Pixi for package & env mgmt; PR#93
  * edit `envs/environment-dev.yaml` to set Python 3.14 and hide dev packages
  * `pixi import -e default --format conda-env envs/environment-dev.yaml` to get minimal packages in
    `default` environment
    * dropped `nodefaults` from `pixi.workspace.channels` because it's irrelevant for Pixi
    * dropped `pip` from `pixi.workspace.dependencies` because we'll add it to `dev` environment
    * dropped `win64` from `pixi.workspace.platforms` because `supervisor` is not supported on Windows
  * `pixi install` created the env and the lock file
    * confirmed with `pixi list nemo_nowcast`
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
  * configured PyCharm:
    * `pixi add pixi-pycharm`
    * set `conda` executable to output of `pixi run 'echo $CONDA_PREFIX/libexec/conda'`
    * renamed interpreter in PyCharm UI to `nemo-nowcast:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly`
    * no need to add `test` environment
    * `pixi run -e test pytest` works
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports
  * added envs for Python 3.12 and 3.13 testing:
    * relax Python version in default env from `"3.14.*"` to `"*"`
    * `pixi add --feature py312 python=3.12`
    * `pixi workspace environment add test-py312 --feature py312 --feature test`
    * `pixi add --feature py313 python=3.13`
    * `pixi workspace environment add test-py313 --feature py313 --feature test`
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
    * `pixi add --feature py314 python=3.14`
    * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * added `prefix-dev/setup-pixi@*,` to allowed actions list in 43ravens org settings
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`
    * force lock file update here because it always gets out of sync here



#### Sat 14-Mar-2026

##### NEMO_Nowcast

* continued changing to use Pixi for package & env mgmt; PR#93
  * added `docs` feature and env based on `environment-test.yaml` and `environment-rtd.yaml`
    * `pixi add --feature docs mock pillow sphinx=8.1.3 sphinx-rtd-theme=3.0.0`
    * `pixi add --feature docs --pypi commonmark recommonmark readthedocs-sphinx-ext`
    * no need to add `docs` environment
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * deleted `envs/environment-rtd.yaml`
  * deleted `envs/environment-test.yaml`

Dinner at St. Lawrence


#### Sun 15-Mar-2026

##### NEMO_Nowcast

* finished changing to use Pixi for package & env mgmt; PR#93
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pre-commit`
    * `pixi workspace environment add dev --solve-group default --feature dev`
    * `pixi add --feature dev black hatch pre-commit`  # to get version pins
    * `pixi add --feature dev pytest pytest-cov pytest-randomly`
    * `pixi add --feature dev sphinx=8.1.3 sphinx-rtd-theme=3.0.0`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
  * changed PyCharm to use `nemo_nowcast:dev` interpreter/environment
  * removed `nemo-nowcast` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-dev.yaml`
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt via`pip list`
    * `pixi add -f dev pip`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * renamed `development.rst` to `pkg_development.rst`
  * updated release process docs to use Pixi commands
  * added Pixi badges to README and dev docs
* released v26.1
  * be sure to run `pixi update` after `hatch version` commands



### Week 12

#### Mon 16-Mar-2026

Voltech replaced end-of-life smoke alarms

##### SalishSeaCast

* `download_live_ocean` was delayed by ~2h


##### Miscellaneous

* email to Parker re: root CA issue for wateroffice
  * I suspect that he has outdated (<22.04) OS on his server
* email to Yayla re: her need to change from `xx:30:00` to `xx:00:00` in her ERDDAP `curl` requests
  * I can't reproduce her issue in Nov-2023


##### Security Updates

* Squash-merged `dependabot` PR to update `pyopenssl` to 26.0.0 re: CVE-2026-27448 re: TLS connection
  bypass via unhandled callback exception vulnerability
  * cookiecutter-analysis-repo
  * cookiecutter-MOAD-pypkg
* Squash-merged `pre-commit` PR to update `black` to 26.3.1 re: bug fixe
  * NEMO_Nowcast


##### SOG-Bloomcast-Ensemble

* refactored `super().__init__()` calls for all classes; PR#110 - squash-merged
* refactored `rivers` module; PR#112:
  * changed to f-strings
  * started changing to get river discharge data from `/data/dlatorne/SOG-projects/SOG-forcing/ECget/*_flow`
    files instead of scraping the `wateroffice.ec.gc.ca` pages
    * re: issue #73 and recent late-January offset in Englishman River obs
    * added `rivers.date_range()` method to replace `rivers._date_params()`
    * added ECget files paths for Fraser and Englishman to config
    * removed config elements that were used to get data from wateroffice.ec.gc.ca
    * updated `rivers.get_river_date()` to read from ECget files (that SalishSeaCast now maintains)
    * refactored `rivers.process_data()` to handle obs from ECget files
    * deployed branch on `salish` for a test run; produced bloom date of 20mar



#### Tue 17-Mar-2026

Worked at ESB while Rita was at home

##### SalishSeaCast

* no river discharge obs for SnohomishMonroe
* `crop_gribs 12` was delayed by 2h due to 1 unprocessed file
* `crop_gribs 18` timed out at 16:44 with 528 unprocessed file
  * no files downloaded by `sarracenia` nor available on `hpfx` nor `dd`
  * started another `crop_gribs 18` at ~18:05
  * email from Sandrine at ~19:10 saying that there had been a major HPC storage failure


##### Miscellaneous

* MOAD group mtg; see whiteboard
* EOAS Colloquium; Julie Prytulak, Vanadium from Oceans to Ores
* OS updates warned about low root partition memory
  * cleaned up `/var/cache/apt/` re: nearly full `root` partition on `kudu`
    * started with 13.0 GB in 3945 items
    * ran `sudo apt autoclean`
    * resulted in 10.5 GB in 3349 items
    * flatpak cleanup:
        <!-- markdownlint-disable MD031 -->
        ```bash
        flatpak update --appstream
        flatpak update
        flatpak uninstall --unused\
        ```
        <!-- markdownlint-enable MD031 -->
    * deleted a bunch of old kernels with guidance from askubuntu
      (<https://askubuntu.com/questions/345588/what-is-the-safest-way-to-clean-up-boot-partition>)
        <!-- markdownlint-disable MD031 -->
        ```bash
        uname -r  # in-use kernel - **don't delete**
        dpkg --list 'linux-image*' | grep ^ii  # installed kernels
        sudo apt remove linux-image-VERSION  # remove all but in-use and previous kernels
        sudo apt autoremove  # remove pkgs associated w/ removed kernels
        ```
        <!-- markdownlint-enable MD031 -->



#### Wed 18-Mar-2026

##### SalishSeaCast

* `crop_gribs 18` timed out at ~02:05 with 528 files unprocessed
* email from Sandrine at 03:40 saying that HRDPS outage issue was resolved
* `collect_weather 18 2.5km 2026-03-17` finished at ~06:40
* `collect_weather 00 2.5km` and `crop_gribs 00` finished at ~07:10
* `collect_weather 06 2.5km` and `crop_gribs 06` finished at ~07:40
* `forecast2` runs started at ~07:41
* manually ran `crop_gribs 18 --backfill 2026-03-17`
* `forecast2` runs finished at ~08:40
* `crop_gribs 12` stalled with 1 file unprocessed
  * without intervention it will stall automation until ~15:40
  * decided to not intervene
* `crop_gribs 18` stalled with 1 file unprocessed



#### Thu 19-Mar-2026

##### Miscellaneous

* email from Rhian Evans at UTAS Australia re: datasets from ERDDAP for krill research
  * follow-up from Apr-2025
  * 15-20 minutes per day of full depth (Whole domain, I presume)
  * Susan suggests we publish day averaged fields on ERDDAP
* Phys Ocgy seminar
  * Yayla Sezginer, CIOOS, Real-time OA & Hypoxia Monitoring App


##### SalishSeaCast

* `get_onc_ctd` and 18mar26 comparison plot for ONC central node failed due to no data
  * probably due to maintenance cruise operations
* no obs for Nisqually River


##### Security Updates

* Squash-merged dependabot PR to update `pypdf` to 6.9.1 re: CVE-2026-33123 re: long runtimes and/or
  large memory usage vulnerability
  * SalishSeaNowcast
* Squash-merged `pre-commit` PRs to update `black` to 26.3.1 re: bug fixes
  * erddap-datasets
  * SalishSeaTools
  * SalishSeaCmd
  * MoaceanParcels
  * cookiecutter-MOAD-pypkg
  * gha-workflows
  * moad_tools
  * SalishSeaNowcast
  * NEMO-Cmd
  * AtlantisCmd
  * salishsea-site
  * Reshapr


##### 2026 Bloomcast

* removed 5mar lines from bloomcast evolution file


##### erddap-datasets

* started work on publishing day-avg datasets:
  * physics


##### Atlantis

* mtg w/ Raisha, Susan & Beth re: recent Atlantis runs failure issue



#### Fri 20-Mar-2026

##### SalishSeaCast

* `get_onc_ctd` for both ONC central and east nodes failed due to no data
  * probably due to maintenance cruise operations


##### SOG-Bloomcast-Ensemble

* finished refactoring `rivers` module; PR#112 - squash-merged
  * updated `test_rivers` to reflect `rivers` module changes
  * deployed to `salish`
* fixed Pixi path in `cronjob.sh`; PR#113 - squash-merged


##### PythonNotes

* continued writing 2026 version of pkgs & envs notebook/slides



#### Sat 21-Mar-2025

##### PyCascades

* Opening
  * CO2 monitoring array
* Permacomputing & Python; Łukasz Langa
  * moving to back Vancouver soon; joining Meta again to facilitate because PSF can't employ him in
    Canada
  * permaculture
  * `conch` shell
  * `bitrot` package
  * textbundle? for notes
    * fsnotes?
  * Python free-threading may be the default in 2028
  * packaging:
    * ci-build-wheel
    * b-ware for android
  * as a consumer:
    * keep and test backups
    * own hardware, software and data
    * choose repairable products
    * cull subscriptions
  * as a developer
    * use newest Python
    * use trivial data formats
    * don't over use LLMs
    * keep things offline to avoid cert expiry issues
    * support Python
* Climbing out of Fixture Hell, Indirectly; Sammie Jiang
  * `indirect=True` parameter of `mark.parameterize()`
  * `request.param`
  * test describes what it needs, fixture describes how to build it
    * but can lead to a fixture maze
  * scope confusion:
* Graceful Deletes, Queues, Tasks & Distributed State Mgmt, Chantel Chan & Tazim Mokammel
  * Cohere, North project (agent platform)
  * Inngest event-driven durable execution platform
* Anti-Patterns in A/B Testing, Stephen Pettinato
* No More Spreadsheets: Building PyLadiesCon Infrastructure with Python & DJango, Mariatta
* The Future of Python: Evolution or Succession, Brett Slatkin
  * languages live for ~25 years; Python is 35
  * limitation
    * performance, straight-line and multi-core
    * optional typing
    * lack of extensibility
  * PEP 638: Syntactic Macros
    * extend Python in Python
  * Future:
    * we've done it once: Python 3
    * performance
    * parallelism
    * types
    * macros
    * automated porting via AI tools and agents
  * Existential Crisis
    * do we need programming languages in the age of AI?
      * human language will never be precise enough
* Airflow Between the Cloud: Python Workflows at the Edge, Constance Martineau
  * Airflow is a Python workflow orchestrator; cron on steroids
  * Edge Executor
    * workers poll for tasks via HTTPS
* To Notebook or Not To Notebook: Multilingual Workflows, Rodrigo Silva Ferreira, Posit (new name of RStudio)
  * Quarto; alternative to Jupyter
  * Deepnote
  * Marimo
  * Positron IDE (open source product of Posit PBC)
* Getting Started with Open Source Contribution, Stefanie Molin
  * stefaniemolin.com
  * numpydoc pre-commit hook maintainer
  * suitability of projects to contribute to considerations:
    * license
    * recent activity; spectrum from abandoned to extremely active
    * codebase size
    * tech stack
    * repo access
  * how to get involved
    * sprints
      * pre-commit cascade to other projects story
      * pick an interesting project
      * look for projects that support beginners
    * contribute to documentation
    * browse open issues
      * don't disregard old issues, but confirm that they are still of interest
      * search for meta-issues
    * report a bug
    * make a feature request
* Variables & Objects in Python: It's pointers all the say down, Trey Hunner
* vendors/sponsors
  * Meta: Pyrefly IDE extension
  * GitButler: Git visualization tool by Git/GitHub devs


#### Sun 22-Mar-2025

##### SalishSeaCast

* `crop_gribs 12` delayed runs by ~2h due to 1 unprocessed file


##### PyCascades

* Opening
* Python Stings your Ego: Finding Pride in Community, Not Just Code; Emmanuel Ugwu
* Am I Ready to be a Senior Engineer, Michelle Brenner
* There and Back Again - but by I-5 or the ferry, Justin Castillia
  * MCP and agents on Elastic for planning trips from West Seattle
* When the Baby App Crashed: Coding for Chaos (and Parenthood); Laura Meng
* More. Better. Mario Munoz
* A bridge over (not) troubled waters: Collecting marine data from your couch; Sarah Kaiser & Cassandra Granade
  * home brew chart plotter powered by RaspPy
  * Signal K, Zigbee, ESP32 home, zigbee2mqtt
  * Home Assistant
  * Tailscale VPN
  * Meshtastic open source mesh network
* Creating Music with Python; Herve Viho Aniglo
  * JythonMusic
* Visual Unit Tests & Live Coding, Don Kirkby
  * matplotlib has `@check_figures_equal` decorator that is useful for testing against reference
    figures
* Introducing T-strings, F-strings with superpowers, Dave Peck
  * PEP 750
  * make f-strings safer and more flexible
  * eager eval of values in `{}`
  * t-strings are not in strings, they are `string.templatelib.Template`
  * t-strings are useful for:
    * trusted/untrusted content
    * grammars
  * code that processes t-strings gets to decide what to do with interpolations
  * `tdom` is HTML templating library built on t-strings, but it's pre-alpha



### Week 13

#### Mon 23-Mar-2026

##### SalishSeaCast

* `collect_river_data Fraser` failed due to obs gap from 21marT07:15 to 23marT12:00
  * caused `make_201702_runoff_file` failure which caused symlinking from 21mar in `upload_forcing`


##### Miscellaneous

* ERDDAP showcase:
  * `erddapy`, Filipe Pires Alavarenga Fernandes (ocefpaf)
    * can be used as engine in `xarray` provided response requested is netCDF-like
      * allows reading `tabledap` datasets
      * also handles filter parameters
    * https://hackmd.io/@iKjr9f0pTj6CZO1DZOjJyw/S1v8jmeqbg#/
  * `positron`, Roy Mendelssohn
    * https://positron.posit.co/
    * https://positron.posit.co/assistant.html
    * https://positron.posit.co/databot.html
    * https://gist.github.com/rmendels/d295bff8c305f3478d25ab9d2f81f178 (prompts)
    * new IDE from Posit (formerly RStudio)
      * based on VSCode
      * positron assistant demo with a collection of prepared prompts to Claude Sonnet 4.6
* tried to understand why Tall's jobs on `nibi` are queued for so long
  * `sinfo -s | head -1 && sinfo -s | rg cpubase` shows that `bynode` and `bycore` are the same
    pools of 685 nodes
    <!-- markdownlint-disable MD031 -->
    ```bash
    squeue -o "%.18i %.8u %.15a %.20j %.2t %.9r %.19S %.10M %.10L %.6D %.5C %.8N %.30P %.10p" | head -1 && \
    squeue -o "%.18i %.8u %.15a %.20j %.2t %.9r %.19S %.10M %.10L %.6D %.5C %.8N %.30P %.10p" \
    --states R --sort=-p | rg cpubase_bynode
    ```
    <!-- markdownlint-enable MD031 -->
    shows that there are only 8 full-node jobs running; there are 169 queued
    * in contrast, there are 11858 by-core jobs running with another 7944 queued
* tested `ruff` in `NEMO-Cmd`
  * `ruff format` produced no surprises; no massive reformatting
  * `ruff check` found 12 issues; many intentional things that I would ignore with `#noqa:`
  * advantages:
    * faster, so smaller CI footprint
    * `ruff check` in `pre-commit` would be stricter than PyCharm
  * decision:
    * probably less churn than I expected
    * no need to rush; wait to see how OpenAI acquisition of Astral pans out


##### Security Updates

* Squash-merged dependabot PRs to update `codecov-action` to 5.5.3 re: dependency updates & bug fixes
  * SalishSeaNowcast
  * gha-workflows
  * AtlantisCmd



#### Tue 24-Mar-2026

Worked at ESB

##### Miscellaneous

* CROCODILE: Tools for rapidly deploying MOM6 regional domains in the Community Earth System Model
  * Speakers: Dan Amrhein and Manish Venumuddula (University Corporation for Atmospheric Research)
  * GitHub
  * tools in earth system models that can be applied to regional modelling
    * cyber-infrastructure
  * automate upfront work:
    * grids, boundary conditions, obs, executable
    * "build the chassis"
    * `CrocoDash`
      * Jupyter dashboard
        * grid generations
        * bathymetry:
          * GEBCO global high resolution dataset
          * explainable bathy editing
        * vertical grid
        * model configuration:
          * not YAML, but like what we do in `SalishSeaCmd`
        * forcing files from CESM:
          * boundary conditions
          * surface forcing
          * runoff
          * tides
      * shareable configurations
      * reminds me of NEMO relocatable model presentation from a year or 2 ago
      * will probably contribute to poorly informed modeling like Susan saw at Ocean Sciences re:
        alkalinity injection
  * `CrocoLake`
    * cloud-optimized observations
    * tools for fast model/obs comparisons
    * "gateway drug to model assimilation"
  * features roadmap
    * extend to CICE
    * integrate WW3 (coupling exists because CESM)
    * cycling data assimilation
    * region MOM6 diagnostics
    * automatic downscaling from global ESMs
    * AI emulation
  * workshop last week of Sep
* commented on https://github.com/MetPX/sarracenia/discussions/1623 re: use of f-strings in sarracenia
  logging messages
* email to Mark Hahn re: our inability to get `nibi` usage close to our rrg cores allocation
  * Susan showed me https://portal.alliancecan.ca/slurm/?system=%22nibi%22&metric=%22cpu%22 usage page


##### Security Updates

* Squash-merged `dependabot` PR to update `pyopenssl` to 26.0.0 re: CVE-2026-27448 re: TLS connection
  bypass via unhandled callback exception vulnerability
  * cookiecutter-djl-pypkg



#### Wed 25-Mar-2026

##### SalishSeaCast

* confirmed that there is no Fraser discharge obs on wateroffice site for 22mar
  * copied 21mar line to persist it to 22mar
* `make_forcing_links ssh` timed out after 1h at ~10:05
  * re-ran manually at ~11:35


##### Miscellaneous

* checked on `nibi`
  * 1 of Tall's jobs ran overnight but too almost 2x normal time
    * next one is scheduled to start 26marT13:28
  * share of bynode jobs is a little looking better
  * email to Mark bounced


##### PythonNotes

* finished draft of 2026 version of pkgs & envs notebook/slides



#### Thu 26-Mar-2026

##### SalishSeaCast

* discovered that `download_results arbutus nowcast` also failed yesterday
  * re-ran manually


##### Miscellaneous

* checked on `nibi`
  * next Tall job scheduled to start 26marT19:50 Eastern
  * share of bynode jobs is better
  * cores allocated/used: 93k/65k, down from 134k/117.5k on 22mar
  * resent email to Mark


##### `nibi`

* ran 31d test on 2 nodes with 21x37 decomposition and `#SBATCH --switches=1` directive
  * insta-run; 4h28m15s or ~1h slower than sep2025 benchmarks


##### Security Updates

* Squash-merged dependabot PR to update `pypdf` to 6.9.2 re: CVE-2026-33699 re: infinite loop
  vulnerability
  * SalishSeaNowcast



#### Fri 27-Mar-2026

##### Miscellaneous

* checked on `nibi`
  * commands:
    <!-- markdownlint-disable MD031 -->
    ```bash
    alias sqp='squeue -o "%.18i %.8u %.15a %.20j %.2t %.9r %.19S %.10M %.10L %.6D %.5C %.8N %.30P %.10p" --sort=-p'
    sinfo -s | head -1 && sinfo -s | rg cpubase
    sqp --states R | head -1 && sqp --states R | rg cpubase_bynode
    sqp --states R | rg cpubase_bynode | wc -l
    sqp --states PD | rg cpubase_bynode | wc -l
    sqp --states R | rg cpubase_bycore | wc -l
    sqp --states PD | rg cpubase_bycore | wc -l
    ```
    <!-- markdownlint-enable MD031 -->
  * bynode jobs running/queued: 49/164, up from 38/138 yesterday
  * bycore jobs running/queued: 8867/17871, up from 5735/8213
  * cores allocated/used: 105k/79k, up from 93k/65k yesterday
  * Tall's 01mar10 job got insta-run after 01feb10 took 6h10m12s
  * reply from Mark:
    * he thinks that 12h walltime requests are short-ish
    * dependent jobs are not considered by the scheduler until they become eligible
    * he's curious about the shape of our jobs:
      * why 189 + 1?
      * can we use multiple nodes?
    * "Any period in which you don't have an eligible job pending is lost opportunity"
      * that suggests we should "complete" with ourselves to ensure that there are always eligible jobs
    * bynode vs. bycore balance is due to demand, not policy
    * recommendations:
      * concurrent jobs chains to ensure enough eligibility to use 298 cores
      * longer job durations
    * how did we arrive at whole node use?
      * he guesses cpu efficiency because it's not memory efficient
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 1/47
    * b2 (<=12h) running/queued: 8/19
    * b3 (<=24h) running/queued: 7/11
    * b4 (<=72h) running/queued: 10/45
    * b5 (<=168h) running/queued: 20/36
* updated Pycharm to 2025.3.4 on `khawla`


##### SalishSeaCast

* no obs for Greenwater River


##### Security Updates

* Squash-merged `dependabot` PRs to update `requests` to 2.33.0 re: CVE-2026-25645 re: insecure temp file reuse
  vulnerability
  * Reshapr
  * SalishSeaCmd
  * SalishSeaTools
  * SalishSeaNowcast
  * moad_tools
  * NEMO_Nowcast
  * ECget
  * SOG-Bloomcast-Ensemble
  * cookiecutter-MOAD-pypkg
  * cookiecutter-analysis-repo
  * salishsea-site
  * SalishSeaCast/docs
  * FUN
  * AtlantisCmd
  * MOAD/docs
  * NEMO-Cmd
  * MoaceanParcels
  * cookiecutter-djl-pypkg
  * erddap-datasets
* Squash-merged `dependabot` PR to update `cryptography` to 46.0.6 re: CVE-2026-34073 re:
  incomplete DNS name constraint enforcement on peer names issue
  * NEMO-Cmd


##### NEMO-Cmd

* researched using `pavelzw/pixi-diff-to-markdown` to update lock files via PRs as an alternative to
  `dependabot`
  * tested it; PR#137 - squash-merged:
    * set SalishSeaCast > Settings > Actions > General > Allow GitHub Actions to create and approve pull requests
    * added `peter-evans/create-pull-request@*` to SalishSeaCast > Settings > Actions > General > Allow specified workflows
    * added `update-pixi-lockfile.yaml`
    * had to merge PR to be able to test workflow
    * had to add `pixi global install pixi-diff-to-markdown` to the "Update lockfile" step
    * manual workflow run generated PR#139 - squash-merged
      * tested branch locally before merging
    * interestingly, the `cryptography` update that `dependabot` generated today wasn't included in
      the Pixi lock file update, presumably because the build isn't on conda-forge yet
  * do I actually care to be notified of security vulnerabilities?



#### Sat 28-Mar-2026

##### Miscellaneous


* checked on `nibi`
  * power outage


##### SalishSeaCast

* `download_results nowcast-green` was extremely slow
  * finished at ~22:37


##### AtlantisCmd

* updated milestone v25.2 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones
* started changing to use Pixi for package & env mgmt; PR#108
  * edit `pyproject.toml` to prepare:
    * change `license-files = { paths = ["LICENSE"] }` to `license-files = [ "LICENSE" ]`
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
  * `pixi workspace platform add linux-64 osx-64 win-64`
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes` to VCS
  * edit `envs/environment-dev.yaml` to hide `nodefaults` channel and dev packages
  * `pixi import -e default --format conda-env envs/environment-dev.yaml` to get minimal packages in
    `default` environment
    * dropped `pip` from `pixi.workspace.dependencies` because we'll add it to `dev` environment
  * `pixi install` created the env and the lock file
    * confirmed with `pixi list atlantiscmd`
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
  * had to manually add `nemo-cmd = { git = "https://github.com/SalishSeaCast/NEMO-Cmd.git" }` to
    `[tool.pixi.pypi-dependencies]`
    * alternative was to set `tool.hatch.metadata.allow-direct-references` to `true` which resulted
      in `nemo-cmd` being added to `project.dependencies`, not `tool.pixi.pypi-dependencies`
  * configured PyCharm:
    * `pixi add pixi-pycharm`
    * set `conda` executable to output of `pixi run 'echo $CONDA_PREFIX/libexec/conda'`
    * renamed interpreter in PyCharm UI to `atlantis-cmd:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly --pinning-strategy semver`
    * `pixi workspace environment add -f test --solve-group default test`
    * `pixi run -e test pytest` works
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * added `omit = [ ".pixi/*" ]` to `tool.coverage.run`
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
    * `pixi add --feature py314 python=3.14`
    * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * added `prefix-dev/setup-pixi@*,` to allowed actions list in SS-Atlantis org settings
  * changed `pytest-with-coverage` workflow to use `prefix.dev/setup-pixi` instead of reusable workflow
    because AtlantisCmd has special needs for running `pytest`
    * force lock file update here because it always gets out of sync here
  * added `docs` feature and env based on `environment-test.yaml` and `environment-rtd.yaml`
    * `pixi add --feature docs mock pillow`
    * `pixi workspace environment add -f docs --solve-group default docs`
    * `pixi add --feature docs mock pillow --pinning-strategy semver`
    * `pixi add --feature docs sphinx=8.1.3 sphinx-rtd-theme=3.0.0`
    * `pixi add --feature docs --pypi commonmark recommonmark readthedocs-sphinx-ext --pinning-strategy semver`
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs



#### Sun 29-Mar-2026

##### Miscellaneous

* checked on `nibi`
  * compute nodes came back online at ~22:30 UTC yesterday
    * All jobs that were running before the power outage failed. Job queue was preserved
  * bynode jobs running/queued: 215/107, up/down from 49/164 on Friday
  * bycore jobs running/queued: 5388/7799, down from 8867/17871 on Friday
  * cores allocated/used: 125k/72k, up/down from 105k/79k on Friday


##### analysis-cookiecutter-repo

* started changing to Pixi based on 26feb work in Glasgow; PR#49
  * added Pixi environments lines to cookiecutter `.gitignore`
    <!-- markdownlint-disable MD031 -->
    ```gitignore
    # pixi environments
    .pixi/*
    !.pixi/config.toml
    ```
    <!-- markdownlint-enable MD031 -->
  * added cookiecutter `.gitattributes` file
  * added cookiecutter `pixi.toml` file
    * `workspace.authors` and `workspace.name` use template variables

  * drop
    * `notebooks/environments.yaml`
    * `envs/environments.yaml`
    * `envs/requirements.txt`
    * `envs/`
  * add GHA `pixi-update-lockfile` workflow
  * update MOAD "Analysis Repositories" docs section


##### PythonNotes

* reviewed 2026 pkgs & envs slides with Susan
  * add example of a stdlib module
    * `copy`, `importlib`, `datetime`
  * change module example to `salishsea_tools.viztools` re: `set_aspect()`
  * drop early mention of lock files
  * rework/split terminology slide
  * do you need to run `pixi install` after `add` or `remove`? No
  * move some stuff to "extra" slides:



### Week 14

#### Mon 30-Mar-2026

##### PythonNotes

* continued polishing 2026 pkgs & envs slides


##### 2026 Bloomcast

* discovered that runs have been failing since 24mar due to unchanged wind data date each day
  * caused by comments in Fraser obs file being included in bloomcast `raw_date`
  * fixed in PR#116


##### Security Updates

* Squash-merged `dependabot` PRs to update `cryptography` to 46.0.6 re: CVE-2026-34073 re:
  incomplete DNS name constraint enforcement on peer names issue
  * FUN
  * SalishSeaTools
  * SalishSeaNowcast
  * SOG-Bloomcast-Ensemble
  * cookiecutter-MOAD-pypkg
  * salishsea-site
  * moad_tools
  * SalishSeaCmd
  * Reshapr
  * NEMO_Nowcast
  * cookiecutter-djl-pypkg
* Squash-merged `dependabot` PRs to update `codecov-action` to 6.0.0 re: node24 support
  * SalishSeaNowcast
  * gha-workflows
* Squash-merged `dependabot` PRs to update `setup-micromamba` to 3.0.0 re: node24 support
  * SalishSeaNowcast
  * erddap-datasets
  * rwhite/numeric_2024
  * moad_tools
  * gha-workflows
  * salishsea-site
* Squash-merged `dependabot` PR to update `setup-pixi` to 0.94 re: feature updates
  * NEMO-Cmd


##### analysis-cookiecutter-repo

* continued changing to Pixi; PR#49
  * tested the work so far:
    * cloned empty `SalishSeaCast/analysis-pixi` repo to `MOAD/` as `analysis-pixi`
    * ran `cookiecutter` in temporary Pixi workspace with:
      * `pixi exec cookiecutter -f gh:UBC-MOAD/cookiecutter-analysis-repo --checkout pixi`
      * `cd analysis-pixi; pixi install` revealed that the is no build of `cmd2` for the `osx-arm64`
        platform
        * removed `osx-arm64` platform from cookiecutter `pxi.toml` and tested again successfully
  * dropped
    * `notebooks/environments.yaml`
    * `envs/environments.yaml`
    * `envs/requirements.txt`
    * `envs/`
  * cleaned up the temporary Pixi workspace with:
    * `pixi clean cache --exec`
  * set SalishSeaCast > Settings > Actions > General > Allow GitHub Actions to create and approve pull requests
  * added `peter-evans/create-pull-request@*` to UBC-MOAD > Settings > Actions > General > Allow specified workflows


##### MOAD/docs

* started to update MOAD "Analysis Repositories" docs section
* posted vote on #moad-python-notes for importance of laptop instructions for repos



#### Tue 31-Mar-2026

Worked at ESB while Rita is at home

##### Miscellaneous

* met w/ Becca re: starting runs on HPC
  * TODO: figure out restart file frequency control in `namelist.time` - done
    * `ln_rst_list` selects between `nn_stock` (restart file frequency in time steps) and
      `nn_stocklist` (list of time steps to create restart files at)
    * restart files are always created at the end of the run, regardless of above settings
* MOAD group mtg; see whiteboard
  * live group coding on Jose's model/obs comparison notebook resulted in several orders of magnitude
    speed up
* started preparing to write spec doc for new servers:
  * read old emails to try to recall how our UDC storage capacity has evolved
* created when2meet for intro to Pixi session


##### SalishSeaCast

* first run of `archive_tarball` to work without intervention since `robot.nibi` became available



## April
<!-- markdownlint-disable MD001 -->
#### Wed 1-Apr-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:40


##### `nibi`

* checked on `nibi`
  * cores allocated/used: 101k/60k, down from 125k/72k on 29mar
  * bynode jobs running/queued: 157/93, down from 215/107 on 29mar
  * bycore jobs running/queued: 9722/12024, up from 5388/7799 on 29mar
  * Tall's 6-9 month jobs are getting near-insta-run
  * Jose's 1 core eval jobs are getting insta-run
  * look at different bynode queues:
    <!-- markdownlint-disable MD031 -->
    ```bash
    for queue in {1..5}; \
      do echo b${queue}:; \
      for state in R PD; \
        do sqp --states ${state} | rg cpubase_bynode_b${queue} | wc -l; \
      done; \
    done
    ```
    <!-- markdownlint-enable MD031 -->
    * b1 (<=3h) running/queued: 3/4
    * b2 (<=12h) running/queued: 13/13
    * b3 (<=24h) running/queued: 28/2
    * b4 (<=72h) running/queued: 19/4
    * b5 (<=168h) running/queued: 93/70
  * replied to Mark


##### Miscellaneous

* installed Pixi Code extension for VSCode in reStructuredCode profile
  * also found Pixi VSCode
  * neither are official, but the recommendation of Pixi Code comes from the Microsoft Python environments
    extension, so it has some blessing


##### Security Updates

* Squash-merged `dependabot` PRs to update `pygments` to 2.20.0 re: CVE-2026-4539 re:
  regex DoS due to inefficient regex for GUID matching vulnerability
  * ECget
  * salishsea-site
  * FUN
  * Reshapr
  * SalishSeaNowcast
  * SalishSeaCast/docs
  * SalishSeaTools
  * MOAD/docs
  * SOG-Bloomcast-Ensemble
  * moad_tools
  * SalishSeaCmd
  * NEMO_Nowcast
  * gha-workflows
  * NEMO-Cmd
  * MoaceanParcels
  * erddap-datasets


##### analysis-cookiecutter-repo

* squash-merged PR#49 re: change to use Pixi


##### MOAD/docs

* finished updating MOAD "Analysis Repositories" docs section; PR#69
* started writing new Pixi docs section; PR#70
  * moved Conda docs to archival docs



#### Thu 2-Apr-2026

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:40
* `download_live_ocean` timed out at 11:39
  * re-ran manually at ~11:50
    * timed out at 14:53
  * re-ran manually at ~14:55
    * success at 15:09


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 110k/64k, up from 101k/60k on 1apr
  * bynode jobs running/queued: 132/118, down/up from 157/93 on 1apr
  * bycore jobs running/queued: 7681/13382, down/up from 9722/12024 on 1apr
  * Tall's 6-9 month jobs are running
  * Jose's 1 core eval jobs are getting insta-run
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 2/35
    * b2 (<=12h) running/queued: 13/20
    * b3 (<=24h) running/queued: 5/1
    * b4 (<=72h) running/queued: 23/3
    * b5 (<=168h) running/queued: 93/55


##### Miscellaneous

* updated to PyCharm 2026.1 on `khawla`


##### AtlantisCmd

* continued changing to use Pixi for package & env mgmt; PR#108
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * deleted `envs/environment-rtd.yaml`
  * deleted `envs/environment-test.yaml`
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pre-commit`
    * `pixi workspace environment add dev --solve-group default --feature dev`
    * `pixi add --feature dev black hatch pre-commit`  # to get version pins
    * `pixi add --feature dev pytest pytest-cov pytest-randomly`
    * `pixi add --feature dev sphinx=8.1.3 sphinx-rtd-theme=3.0.0`
    * add comments to dependencies table like those in `environment-dev.yaml`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
  * changed PyCharm to use `atlantis-cmd:dev` interpreter/environment
    * PyCharm 2026.1 no longer plays nice with `pixi-pycharm` shim, even after upgrading it to 0.11
    * had to fall back to the work-around of editing `/home/doug/.conda/environments.txt`
  * removed `atlantis-cmd` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-dev.yaml`
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt` via `pip list`
    * `pixi add -f dev pip`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`



#### Fri 3-Apr-2026

**Statutory Holiday** - Good Friday

##### SalishSeaCast

* `NEMO forecast2` run stalled waiting for 1st time step
  * `nowcast6` VM is unreachable
  * `nowcast9` VM doesn't have shared storage mounted
  * recovery started at ~09:50:
    * `arbutus`:
      * killed `watch_NEMO forecast2`
      * deleted tmp run dirs for `forecast2/02apr26` and `nowcast/03apr26`
      * did a hard restart on `nowcast6` from the OpenStack portal
      * `ssh nowcast6 "sudo mount -t nfs -o proto=tcp,port=2049 192.168.238.14:/MEOPAR /nemoShare/MEOPAR"`
      * `nowcast9` is reachable and shows same uptime as `nowcast6` - odd
      * `ssh nowcast9 "sudo mount -t nfs -o proto=tcp,port=2049 192.168.238.14:/MEOPAR /nemoShare/MEOPAR"`
    * `skookum`:
      * `upload_forcing arbutus nowcast+`


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 110k/66k, same/up from 110k/64k on 2apr
  * bynode jobs running/queued: 138/72, up/down from 132/118 on 2apr
  * bycore jobs running/queued: 6896/8720, down from 7681/13382 on 2apr
  * Tall's 3 month end of 2011 job got insta-run
  * Jose's 1 core eval jobs are getting insta-run
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/0
    * b2 (<=12h) running/queued: 19/4
    * b3 (<=24h) running/queued: 27/2
    * b4 (<=72h) running/queued: 23/4
    * b5 (<=168h) running/queued: 69/62


##### AtlantisCmd

* continued changing to use Pixi for package & env mgmt; PR#108
  * updated installation docs
  * updated use docs to `pixi run atlantis ...`
  * updated release process docs to use Pixi commands
  * added Pixi badges to README and dev docs
  * changed `atlantis` command definitions in generated bash scripts to use `pixi run -m ...`



#### Sat 4-Apr-2026

##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 103k/71k, down/up from 110k/66k on 3apr
  * bynode jobs running/queued: 142/72, up/down from 138/72 on 3apr
  * bycore jobs running/queued: 6185/3705, down from 6896/8720 on 3apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/0
    * b2 (<=12h) running/queued: 2/3
    * b3 (<=24h) running/queued: 38/1
    * b4 (<=72h) running/queued: 40/4
    * b5 (<=168h) running/queued: 62/65



#### Sun 5-Apr-2026

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:40


##### AtlantisCmd

* continued changing to use Pixi for package & env mgmt; PR#108
  * dropped `NEMO-Cmd` from VCS revisions section of example YAML file and docs



### Week 15

#### Mon 6-Apr-2026

**Statutory Holiday** - Easter Monday

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:41


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 108k/72k, up from 103k/71k on 4apr
  * bynode jobs running/queued: 64/103, dow/up from 142/72 on 4apr
    * probably because of 8apr scheduled maintenance
  * bycore jobs running/queued: 2695/2478, down from 6185/3705 on 4apr
    * maybe because of 8apr scheduled maintenance, also long weekend effect
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 2/13
    * b2 (<=12h) running/queued: 9/12
    * b3 (<=24h) running/queued: 15/0
    * b4 (<=72h) running/queued: 38/9
    * b5 (<=168h) running/queued: 0/68


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `setup-pixi` to 0.9.5 re: dependency & docs updates and
  a bug fix
  * NEMO-Cmd
  * gha-workflows
* `update-pixi-lockfile` action ran via cron for the first time in `NEMO-Cmd`
  * visibility is lower than `dependabot` PRs
    * no GitHub or email notification of the PR
    * no assignment to me or milestone added to PR; but `dependabot` PRs don't either
    * apart from knowing it was coming, my only queue was its appearance in #ssc-repos
    * this is due to GitHub policy to not trigger workflows from automated PRs when using the default
      `GITHUB_TOKEN`
      * workarounds exist:
        * simplest is manually closing and re-opening the PR
          * tested:
            * auto-assignment works
            * no auto-milestone
  * squash-merged


##### AtlantisCmd

* finished changing to use Pixi for package & env mgmt; PR#108
  * added `atlantis-code` feature and env based on `atlantis-dev.yaml`
    * `pixi import -e atlantis-code --format conda-env envs/atlantis-dev.yaml`
    * `pixi install -e atlantis-code`
      * failed due to no `subversion` available for `win-64`
      * `pixi workspace platform remove win-64`
    * `pixi install -e atlantis-code`
      * success
      * confirmed with `pixi list r-shiny`
    * change default env package pins from `*` to semver ranges
      * `pixi upgrade -f atlantis-code --pinning-strategy semver`
    * added `docs/installation/atlantis_code_dev.rst`
* Squash-merged `dependabot` PR to update `cryptography` to 46.0.6 re: CVE-2026-34073 re:
  incomplete DNS name constraint enforcement on peer names issue
* Squash-merged `dependabot` PR to update `codecov-action` to 6.0.0 re: node24 support
* released v26.1
  * be sure to run `pixi update atlantiscmd` after `hatch version` commands
* Squash-merged `dependabot` PR to update `pygments` to 2.20.0 re: CVE-2026-4539 re:
  regex DoS due to inefficient regex for GUID matching vulnerability
* Squash-merged `dependabot` PR to update `black` to 26.3.1 re: bug fixes


##### SalishSeaNowcast

* updated dev env on `khawla`
* drop 201702 runoff file processing; PR#445:
  * branch: `drop-make_201702_runoff_file`
  * no longer run `make_201702_runoff_file` worker
  * no longer create `R201702DFraCElse_{:y%Ym%md%d}.nc` files
  * no longer upload those files to `arbutus`, `nibi`, `optimum`, or `orcinus`
  * delete the `make_201702_runoff_file` worker and its test suite code
  * deployed the branch to `skookum` for testing
    * restarted `manager` to load updated config & `next_workers` module



#### Tue 7-Apr-2026

##### Miscellaneous

* RIP Pandas, Welcome Polars webinar
  * Marie-Hélène Burle, SFU
  * https://mint.westdri.ca/python/wb_polars2
  * https://mint.westdri.ca/python/wb_polars2_slides
  * Features:
    * Rust
    * GIL released for multi-threading
    * different indexing (better?)
    * eager and lazy modes
    * query optimizer
    * out of core capable
    * Apache Arrow storage
    * consistent handling of missing data
  * different syntax
  * use Polars if you are starting from scratch
  * Missing data:
    * `polars.null` vs. `numpy.nan`, `None`, `NaT`, `pandas.NA`
      * note that `NaN` is a float with specific meaning
  * Group by:
    * Polars has less/no need for `lambda` and `df.apply()`, repeated/nested `df.groupby()`, or masks
    * Polars is easier to write and 5-10x faster
  * Marie's benchmark comparisons use best Pandas code from Alex; maybe not the code one would write first
  * Lazy evaluation:
    * FizzBuzz example
    * `LazyFrame` and `collect()` method instead of `DataFrame`
    * Polars is 5x faster with `DataFrame`, 7x faster with `LazyFrame`
    * Polars has ~30% smaller memory demand
  * Medium size dataset:
    * 200k rows
    * `LazyFrame` uses `scan_csv()` instead of `read_csv()`
    * lazy API has 17x speedup and 249 times less memory demand
  * Too big for memory datasets:
    * South African bird species: 12.3G csv, 25m rows x 50 cols
    * would be 0.5G as a Apache Parquet file
    * Polars reads Parquet 28x faster than Pandas
    * lazy API is the solution, but primarily because the query is reducing the dataset to get the result
  * lazy API is GPU compatible
  * Q&A:
    * Polars docs are excellent
    * M-HB has Polars courses on her SFU site
    * query optimizer results in faster transformations and calculations
* MOAD group mtg; see whiteboard
* EOAS Colloquium; Karen Holmberg, NYU, Paleofuturism
* 2026 allocation on `nibi` started:
  * 306 core-years
  * 55 TiB = 60.473 TB on `/project`
  * 237 TiB = 260.584 TB on `/nearline`
* continued working on compute upgrade plan
  * started mapping storage sizes, implementation and use


##### SalishSeaCast

* no Greenwater River obs
* Fraser River water quality buoy site TLS cert expired last night


##### SalishSeaNowcast

* drop 201702 runoff file processing; PR#445:
  * worked successfully in production on `skookum`



#### Wed 8-Apr-2026

CPET at SportsCardiologyBC


##### SalishSeaCast

* no Greenwater River obs


##### SalishSeaNowcast

* squash-merged PR#445 re: removal of `make_201702 runoff file` worker

  * updated production deployment and restarted `manager`


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `cryptography` to 46.0.6 re: CVE-2026-34073 re:
  incomplete DNS name constraint enforcement on peer names issue
  * SalishSeaNowcast
* Squash-merged `dependabot` PRs to update `pygments` to 2.20.0 re: CVE-2026-4539 re:
  regex DoS due to inefficient regex for GUID matching vulnerability
  * SOG
  * SOG-Bloomcast
* Squash-merged `dependabot` PRs to update `requests` to 2.33.0 re: CVE-2026-25645 re: insecure temp file reuse
  vulnerability
  * SOG-Bloomcast


##### MOAD/docs

* continued writing new Pixi docs section; PR#70
  * used Junie to write the draft of an intro to Pixi section:
    * prompt:
      * Please write an introduction to Pixi (https://pixi.prefix.dev/latest/) for users with minimal
        knowledge of Python dependency and environment management tools. Use reStructuredText markup
        for the document.
    * Junie's plan (using Gemini 3 Flash model):
      1. Research Pixi key features and benefits for beginners.
      2. Draft the introduction to Pixi in `pixi_pkg_env_mgr.rst`.
         * Explain what Pixi is (package and environment manager).
         * Highlight benefits: single tool, fast, reproducible, works across platforms.
         * Compare/Contrast with traditional tools (pip, venv, conda) in simple terms.
      3. Add installation instructions.
      4. Add basic usage guide.
         * `pixi init`
         * `pixi add`
         * `pixi run`
         * `pixi shell`
      5. Verify the reStructuredText syntax and flow.
      6. Submit the changes.
    * Junie's work summary:
      **Summary**
      * Wrote an introduction to Pixi for users with minimal knowledge of Python dependency management
        in reStructuredText format.
      **Changes**
      * Updated `/media/doug/warehouse/MOAD/docs/pixi_pkg_env_mgr.rst` with comprehensive documentation on Pixi.
      * Included an explanation of what Pixi is and its advantages (reproducibility, speed, unified tooling).
      * Added installation instructions for macOS, Linux, and Windows.
      * Provided a basic usage guide for initializing projects, adding packages, and running commands
        in the environment.
      **Verification**
      * Verified the reStructuredText syntax using the `lint` tool, which reported no errors.
      * Confirmed the content is clear and accessible for beginners while adhering to the project's
        documentation style.
  * started editing what Junie wrote


#### Thu 9-Apr-2026

##### SalishSeaCast

* no Greenwater River obs
* Fraser River water quality buoy site TLS cert still not updated
  * sent email to Jenn


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `cryptography` to 46.0.7 re: CVE-2026-39892 re:
  buffer overflow vulnerability
  * SalishSeaNowcast
  * SalishSeaCmd
  * AtlantisCmd
  * salishsea-site
  * NEMO-Cmd
  * moad_tools
  * SalishSeaTools
  * Reshapr
  * FUN
  * SOG-Bloomcast-Ensemble
  * NEMO_Nowcast
  * cookiecutter-MOAD-pypkg
  * cookiecutter-djl-pypkg


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 97k/71k, down from 108k/72k on 6apr
  * bynode jobs running/queued: 216/97, up/down from 64/103 on 6apr
  * bycore jobs running/queued: 2849/8232, up from 2695/2478 on 6apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/12
    * b2 (<=12h) running/queued: 13/23
    * b3 (<=24h) running/queued: 36/18
    * b4 (<=72h) running/queued: 130/17
    * b5 (<=168h) running/queued: 37/27


##### Miscellaneous

* helped Camryn sort out a `git` error on `nibi` from VCS revision recording in `SalishSeaCmd`
  * changed her `$HOME` to be group readable



#### Fri 10-Apr-2026

##### SalishSeaCast

* no Greenwater River obs
* Fraser River water quality buoy site TLS cert still not updated


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 115k/71k, up/same from 97k/71k on 9apr
  * bynode jobs running/queued: 120/34, down from 216/97 on 9apr
  * bycore jobs running/queued: 5186/2801, up/down from 2849/8232 on 9apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/5
    * b2 (<=12h) running/queued: 2/2
    * b3 (<=24h) running/queued: 17/10
    * b4 (<=72h) running/queued: 58/2
    * b5 (<=168h) running/queued: 43/15


##### SalishSeaNowcast

* updated production deployment and restarted `manager` re: removal of `make_201702_runoff_file` worker


##### Miscellaneous

* helped Camryn sort out a `git` error on `nibi` from VCS revision recording in `SalishSeaCmd`
  * probably a "noisy neighbours" issue on `l4.nibi`
  * added post to #alliance-hcp about issues that Camryn found
* tried to explain to Vicente why he doesn't need/want all of his Parcels runs on a single node
* AAPS collective agreement webinar


##### MOAD/docs

* continued writing new Pixi docs section; PR#70
  * moved Pixi docs to their own directory
  * wrote "Pixi Details" section
  * added link to 2026 pkgs & envs slides notebook


##### PythonNotes

* finished polishing 2026 pkgs & envs slides; PR#5 - squash-merged
* imported `erddap-obs-matching` environment:
  * `pixi import erddap-obs-matching/environment.yaml`
  * `pixi install -e erddap-obs-matching`
  * `mamba env remove -n erddap-obs-matching`
  * `rm erddap-obs-matching/environment.yaml`
  * edited `erddap-obs-matching/make_readme.py` to add "Using the Notebooks" section
  * `cd erddap-obs-matching; pixi run -e erddap-obs-matching python -m make_readme`
* imported `reshapr-intro` environment (as above)
* imported `sphinx-docs` environment (as above)
* imported `xarray-dayavg` environment (as above)



#### Sat 11-Apr-2026

##### SalishSeaCast

* Greenwater River obs restored
* Fraser River water quality buoy site TLS cert was renewed on 9apr
* started uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results2/SalishSea/nowcast-green.202111/
  rsync -rltv --relative 01jan07/ robot.nibi:/project/def-allen/SalishSea/nowcast-green.202111/
  ```
  <!-- markdownlint-enable MD031 -->
  * 8 days took 21m40s
  * 23 days took 60m2s
  * 28 days took 79m42s
  * project ~18 hours per year
  * started mar-dec07 at ~12:55


##### SalishSeaNowcast

* started investigating issue#423 re: DtypeWarning in `make_turbidity_file`; PR#449:
  * it's from `pandas.read_csv()`
  * message from pandas=3.0.2 in dev env is perhaps more informative than the one in the issue:
    DtypeWarning: Columns (0: water depth units) have mixed types. Specify dtype option on import or set low_memory=False.
    tdf = pd.read_csv(turbidity_csv, header=0)
  * inspection shows that "water depth units" has one of 2 values `m` or `NaN`
    * suspect that the root cause of the issue us pandas `NaN` handling
  * fixed by add in `dtype={"water depth units": str}` to `read_csv()`
  * tested by stepping through code
  * discussed deployment without additional testing w/ Susan
  * deployed branch to `skookum` for testing


##### SalishSeaCmd

* updated Pixi lock file, mostly as a test of updating NEMO-Cmd
* improved installation docs by adding explicit `pixi install`; PR#139 - squash-merged


##### NEMO-Cmd

* improved installation docs by adding explicit `pixi install`; PR#145 - squash-merged


##### MOAD/docs

* continued writing new Pixi docs section; PR#70
  * added "Migrating to Pixi-Powered SalishSeaCmd" section



#### Sun 12-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2008 took 1014m30s == 16.9h
* Susan and I both checked results from PR#449 test deployment re: DtypeWarning in `make_turbidity_file`
  * looks good



### Week 16

#### Mon 13-Apr-2026

##### SalishSeaNowcast

* squash-mercurial PR#449 re: DtypeWarning in `make_turbidity_file`
  * updated production deployment


##### Dependency Updates

* Squash-merged dependabot PR to update `pypdf` to 6.10.0 re: CVE-2026-40260 memory exhaustion
  vulnerability
  * SalishSeaNowcast


##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2009


##### Miscellaneous

* started looking at `nibi:/project/rrg-allen/`
  * suggested at Susan ask admins to remove directories for emeritus group members
  * created `/project/rrg-allen/SalishSea/nowcast-green.202111/`
* MEOPAR NEMO webinar:
  * wwatch3 in ANHA configs; Enrico Pochini, UofA
  * Taylor column and sea ice in Chukchi Sea; Spenser Ross, UofT
    * delayed ice melt areas


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 122k/69k, up/down from 115k/71k on 10apr
  * bynode jobs running/queued: 108/46, down/up from 120/34 on 10apr
  * bycore jobs running/queued: 14621/9622, up from 5186/2801 on 10apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/28
    * b2 (<=12h) running/queued: 0/3
    * b3 (<=24h) running/queued: 49/8
    * b4 (<=72h) running/queued: 29/0
    * b5 (<=168h) running/queued: 30/12


##### MOAD/docs

* continued writing new Pixi docs section; PR#70
  * revised "Migrating to Pixi-Powered SalishSeaCmd" section re: Susan's review
  * added "Migrating Your Analysis Repository to Pixi" section


##### SalishSeaCmd

* improved installation docs re: Susan's review of MOAD/docs "Migrating to Pixi-Powered SalishSeaCmd" section
  * PR#140



#### Tue 14-Apr-2026

Worked at ESB while Rita was at home

##### SalishSeaCast

* MSC switched to their new HPC platform and HRDPS landed ~15 minutes early
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2009 has taken ~24h


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 131k/96k, up from 122k/69k on 13apr
  * bynode jobs running/queued: 99/89, down/up from 108/46 on 13apr
  * bycore jobs running/queued: 12404/17244, down/up from 14621/9622 on 13apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/7
    * b2 (<=12h) running/queued: 2/8
    * b3 (<=24h) running/queued: 53/20
    * b4 (<=72h) running/queued: 15/23
    * b5 (<=168h) running/queued: 29/31
  * Tall's y2013 job has no reservation due to lots of higher priority jobs running
  * Camryn's present test job is spread across 4 nodes
  * Vicente's evaluation jobs are running
* removed all except `jvalenti/` from `/project/rrg-allen/`
* `/project/def-allen/SalishSea/forcing/` uses 299G


##### Miscellaneous

* MOAD group mtg; see whiteboard
  * people using `nowcast-green.202111`:
    * Vicente
    * nobody relying on restarts


##### Dependency Updates

* Squash-merged dependabot PRs to update `pytest` to 9.0.3 re: CVE-2025-71176 insecure tempdir
  vulnerability, bug fixes & docs improvements
  * ECget
  * NEMO-Cmd
  * SalishSeaCmd
  * FUN
  * salishsea-site
  * MoaceanParcels
  * SOG-Bloomcast-Ensemble
  * Reshapr
  * SalishSeaTools
  * moad_tools
  * SalishSeaNowcast
  * NEMO_Nowcast
  * AtlantisCmd
  * SOG
  * SOG-forcing
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `pillow` to 12.2.0 re: CVE-2026-40192 FITS image GZIP decompression
  bomb vulnerability
  * MoaceanParcels
  * moad_tools
  * Reshapr
  * SalishSeaTools
  * SOG-Bloomcast-Ensemble
  * SOG-Bloomcast
* Squash-merged dependabot PR to update `peter-evans/create-pull-request` to 8.1.1 re: dependency updates
  * NEMO-Cmd
* Squash-merged dependabot PR to update `actions/github-script` to 9 re: feature updates
  * gha-workflows
* Squash-merged dependabot PR to update `prefix-dev/setup-pixi` to 0.9.5 re: dependency & docs updates
  * AtlantisCmd



#### Wed 15-Apr-2026

Dentist appt

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2009 took ~32h50m
  * 2026 finished
* `download_live_ocean` was delayed until 11:17


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 125k/100k, down/up from 131k/96k on 14apr
  * bynode jobs running/queued: 81/70, down from 99/89 on 14apr
  * bycore jobs running/queued: 11847/4731, down from 12404/17244 on 14apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 1/14
    * b2 (<=12h) running/queued: 6/0
    * b3 (<=24h) running/queued: 20/15
    * b4 (<=72h) running/queued: 27/4
    * b5 (<=168h) running/queued: 27/37
  * Tall's y2013 job has reservation for 20:05 Eastern today


##### Miscellaneous

* set up MacBook Air for Pixi presentation tomorrow and practiced it


##### MOAD/docs

* finished writing new Pixi docs section; PR#70 - squash-merged
  * moved docs about importing Conda envs in to Pixi workspaces to their own section
  * added "Adding a New Pixi Environment" section



#### Thu 16-Apr-2026

Worked at ESB to lead Intro to Pixi session


##### Miscellaneous

* MOAD Intro to Pixi session
  * at least 2 typos in slides
* helped Vicente sort out a Git merge mess due to not committing for a long time, and committing huge
  netCDF files
* Phys Ocgy seminar:
  * Jonathan Izert, CCCMa, CanTODS downscaled 3-oceans model
* mtg w/ Stefan re: VMs and `Crowdstrike`
  * he suggested talking to ARC about storage for our upgrade
  * we presently have ~164T

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2025 started at ~11:00


##### Atlantis

* group mtg



#### Fri 17-Apr-2026

Started 2025 income tax; see `lizzy:/media/doug/warehouse/shared/finances/TaxReturns/2025/2025TaxReturnsNotes.md`

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:45
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2025 was less than half complete at 09:35


##### PythonNotes

* fixed typos in pkgs & envs slide notebook that were noticed during yesterday's presentation


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 106k/74k, down from 125k/100k on 15apr
  * bynode jobs running/queued: 87/68, up/down from 81/70 on 15apr
  * bycore jobs running/queued: 12065/3142, up/down from 11847/4731 on 15apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/20
    * b2 (<=12h) running/queued: 3/5
    * b3 (<=24h) running/queued: 46/4
    * b4 (<=72h) running/queued: 35/1
    * b5 (<=168h) running/queued: 3/39
  * Tall's y2013 job has reservation for 20:49 Eastern tomorrow
  * Camryn's interactive jobs are running
  * Vicente's def-allen 16 2-core jobs are running


##### Dependency Updates

* Squash-merged dependabot PR to update `pypdf` to 6.10.2 re: memory exhaustion & long runtime vulnerabilities
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `mako` to 1.3.11 re: GHSA-v92g-xgxw-vvmm
  path traversal vulnerability
  * SalishSeaNowcast
  * salishsea-site
  * SOG-Bloomcast



#### Sat 18-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2025 took ~53h40m
  * 2024 started at ~17:06


##### MOAD/docs

* Susan did some minor fixes in the "Migrating SalishSeaCmd" section while she did her migration
* added config to handle false failure for anchor on `github.com/conda-forge/miniforge` page
* changed `cfconventions.org` to `cf-convention.github.io` because domain registration renewal is in limbo
  and https://cf-convention.github.io/ works as an alternative


##### Miscellaneous

* researched dependencies for `Sphinx>=9.0.0`:
  * `nbsphinx` should be okay
  * `sphinx-copybutton` should be okay
  * `sphinx-notfound-page` should be okay
  * `sphinx-rtd-theme=3.1` is explicitly for >9
  * is `readthedocs-sphinx-ext` still required? - probably not
    * it is archived on GitHub
  * dependencies may now be:
    * `sphinx`
    * `sphinx-rtd-theme`
    * `pillow`
    * `mock`
    * `commonmark`
    * `recommonmark`
* readthedocs has a GitHub app in beta
  * decided that I don't want to beta test it



#### Sun 19-Apr-2026

Filed 2025 income tax returns.

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:33
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2024 ~45% done at ~09:20


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 107k/49k, up/down from 106k/74k on 17apr
  * bynode jobs running/queued: 66/49, down from 87/68 on 17apr
  * bycore jobs running/queued: 6905/4459, down/up from 12065/3142 on 17apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 2/14
    * b2 (<=12h) running/queued: 5/1
    * b3 (<=24h) running/queued: 10/10
    * b4 (<=72h) running/queued: 37/4
    * b5 (<=168h) running/queued: 12/20
  * Tall's y2013 job started at 03:32 Eastern
  * Vicente's def-allen jobs are running


##### MOAD/docs

* upgraded to `Sphinx=9.1.0`; PR#71 - squash-merged
  * added pinned `docutils=0.22.4`
  * changed `commonmark=0.9.1` and `recommonmark=0.7.1` to `conda-forge` dependencies
  * added `mock=5.2.0` and `pillow=12.2.0` dependencies
  * dropped archived `readthedocs-sphinx-ext`
  * had to make `sphinx-rtd-theme=3.1.0` a PyPI dependency due to a package bug on `conda-forge`
    * https://github.com/conda-forge/sphinx_rtd_theme-feedstock/pull/41



### Week 17

#### Mon 20-Apr-2026

##### SalishSeaNowcast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2024 took ~40h15m~ and finished at ~09:23
  * 2023 started at ~15:00


##### Miscellaneous

* checked the memory I had that one couldn't make symbolic links across file systems or NFS mounts
  * it appears to not be the case; I created a symlink on `/results/SalishSea/` to an output dir on
    `/results2/SalishSea/...`


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 123k/78k, up from 107k/49k on 19apr
  * bynode jobs running/queued: 93/240, up from 66/49 on 19apr
  * bycore jobs running/queued: 10238/2224, up/down from 6905/4459 on 19apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/15
    * b2 (<=12h) running/queued: 5/1
    * b3 (<=24h) running/queued: 30/7
    * b4 (<=72h) running/queued: 49/186
    * b5 (<=168h) running/queued: 9/31
  * Tall's y2013 is running; y2014 is queued on b4 in 2 parts due to forcing change
  * Vicente's def-allen jobs are running



#### Tue 21-Apr-2026

Worked at ESB

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:33
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2023 ~40% done at ~09:00


##### Miscellaneous

* MOAD group mtg; see whiteboard
* tried and failed to help Camryn with VSCode not connecting to `nibi`; repeated auth requests and
  messages about full `/tmp/`
  * she subsequently proved that it was full `/tmp` on `l3` despite what `df` Sandrine
    * probably due to files deleted by ended processes that didn't properly release space
* freed ~12G of space on `kudu` with `sudo apt clean` to purge the cache because there were way too many VSCode
  packages there that `sudo apt autoclean` didn't remove



#### Wed 22-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2023 finished at ~17:45 and took ~50h45m


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 126k/71k, up/down from 123k/78k on 20apr
  * bynode jobs running/queued: 95/237, up from 93/240 on 20apr
  * bycore jobs running/queued: 14124/1651, up/down from 10238/2224 on 20apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/16
    * b2 (<=12h) running/queued: 0/14
    * b3 (<=24h) running/queued: 10/15
    * b4 (<=72h) running/queued: 77/156
    * b5 (<=168h) running/queued: 8/36
  * Tall's y2013 is running; y2014 is queued on b4 in 2 parts due to forcing change
  * Vicente's on def-allen has 1 job running


##### Miscellaneous

* reviewed notebook from 17apr NOAA NMFS webinar on xarray "data cubes" from ERDDAP
  * https://nmfs-opensci.github.io/NMFSHackDays-2026/topics/2026-04-17/erddap_xarray.html
  * not much new or exciting
    * deceptively easy dask use
    * demo that zarr from S3 is significantly faster


##### Dependency Updates

* Squash-merged dependabot PRs to update `nbconvert` to 7.17.1 re: CVE-2026-39377, CVE-2026-39378
  path traversal vulnerabilities and CVE-2025-53000 unauthorized code execution vulnerability
  * SalishSeaTools
  * SalishSeaCast/docs
  * SOG-Bloomcast-Ensemble
  * MOAD/docs
  * MoaceanParcels
  * erddap-datasets
* Squash-merged dependabot PRs to update `lxml` to 6.1.0 re: CVE-2026-41066 re: XML External Entity (XXE)
  injection vulnerability
  * SalishSeaNowcast
  * SalishSeaTools
  * erddap-datasets


##### Reshapr

* started changing to use Pixi for package & env mgmt; PR#194
  * edit `pyproject.toml` to prepare:
    * change `license-files = { paths = ["LICENSE"] }` to `license-files = [ "LICENSE" ]`
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
  * `pixi workspace platform add linux-64 osx-arm64 osx-64 win-64`
  * added `workspace.exclude-newer = "14d"` to delay package version updates to avoid security patch churn
    * added `exclude-newer.Reshapr = "0d"` to prevent delay for new versions of Reshapr
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes` to VCS
  * edit `envs/environment-user.yaml` to  hide `nodefaults` channel, `pip`, and `--editable ../`
  * `pixi import -e default --format conda-env envs/environment-user.yaml` to get minimal packages in
    `default` environment
  * `pixi install` created the env and the lock file
    * confirmed with `pixi list reshapr`
    * add `.pixi.lock` to Git tracking
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
    * `pixi add "pandas<3.0.0"` to restore pin re: issue#179
  * configured PyCharm:
    * `pixi add pixi-pycharm`
    * set `conda` executable to output of `pixi run 'echo $CONDA_PREFIX/libexec/conda'`
    * added `/media/doug/warehouse/MOAD/Reshapr/.pixi/envs/default` to `/home/doug/.conda/environments.txt`
    * renamed interpreter in PyCharm UI to `reshapr:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly tomli`
    * `pixi workspace environment add test -f test --solve-group default`
    * `pixi add --feature test pytest pytest-cov pytest-randomly tomli --pinning-strategy semver`
    * `pixi run -e test pytest` works
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * added `omit = [ ".pixi/*" ]` to `[tool.coverage.run]`
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports
  * added envs for Python 3.12 and 3.13 testing:
    * relax Python version in default env from `"3.14.*"` to `"*"`
    * `pixi add --feature py312 python=3.12`
    * `pixi workspace environment add test-py312 --feature py312 --feature test`
    * `pixi add --feature py313 python=3.13`
    * `pixi workspace environment add test-py313 --feature py313 --feature test`
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
    * `pixi add --feature py314 python=3.14`
    * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`
    * force lock file update here because it always gets out of sync here
  * added `docs` feature and env based on `environment-test.yaml`, `environment-rtd.yaml`, and recent
    updates in `MOAD/docs`
    * `pixi add --feature docs docutils=0.22.4 sphinx=9.1.0 sphinx-notfound-page=1.1.0`
    * `pixi add --feature docs sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature docs commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * `pixi workspace environment add docs --solve-group default -f docs`
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * deleted `envs/environment-rtd.yaml`
  * deleted `envs/environment-test.yaml`



#### Thu 23-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2022 started at ~08:40


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 117k/64k, down from 126k/71k on 22apr
  * bynode jobs running/queued: 118/324, up from 95/237 on 22apr
  * bycore jobs running/queued: 16756/1984, up from 14124/1651 on 22apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/30
    * b2 (<=12h) running/queued: 59/100
    * b3 (<=24h) running/queued: 19/16
    * b4 (<=72h) running/queued: 36/140
    * b5 (<=168h) running/queued: 4/38
  * Tall's y2013 finished; y2014_late_gemlam is running


##### Reshapr

* finished changing to use Pixi for package & env mgmt; PR#194 - squash-merged
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pip pre-commit`
    * `pixi workspace environment add dev --solve-group default --feature dev`
    * `pixi add --feature dev black hatch pre-commit`  # to get version pins
    * `pixi add --feature dev pytest pytest-cov pytest-randomly tomli`
    * `pixi add --feature dev docutils=0.22.4 sphinx=9.1.0 sphinx-notfound-page=1.1.0`
    * `pixi add --feature dev sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature dev commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
    * updated `/home/doug/.conda/environments.txt` to include `/media/doug/warehouse/MOAD/Reshapr/.pixi/envs/dev`
  * changed PyCharm to use `reshapr:dev` interpreter/environment
  * removed `reshapr-dev` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-dev.yaml`
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt via`pip list`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * updated installation docs to use Pixi
  * updated use and examples docs re: Pixi
  * added SHEM extraction and SLURM script files that were missed in PR#169
  * added Pixi badges to README and dev docs
  * updated release process docs to use Pixi commands
* released v26.1
  * be sure to run `pixi update` after `hatch version` commands



#### Fri 24-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2022 ~60% done at ~08:45; ~70% done at ~17:05
* re-imagining `arbutus` deployment:
  * present configuration:
    * present VMs:
      * Flavor Name: nemo-c16-60gb-90-numa-test
      * RAM: 60GB
      * VCPUs: 16
      * Disk: 30GB
      * Ephemeral Disk: 90GB
    * head node with public IP address: nowcast0
    * NEMO compute nodes: 9, nowcast1 to nowcast9
      * 8 used for run; nowcast8 is not used because it shares a host with fvcom2
      * we compute on 15 cores/VM = 120 cores; 1 core/VM is reserved for software-defined network stack
      * actual use is 117 cores for NEMO and 1 for XIOS
      * XIOS runs on nowcast0, NEMO runs on nowcast1-7,9
      * MPI decomposition is 11x18
    * FVCOM compute nodes: 6, fvcom0 to fvcom5
      * 5 used for wwatch3 runs; fvcom5 is not used because it shares a host with fvcom1
      * we compute on 15 cores/VM = 75 cores; 1 core/VM is reserved for software-defined network stack
    * test node: test-20-04
    * 272 cores total
  * present object storage:
    * 1T, ~65% in use
    * mounted on nowcast0
    * nowcast0 runs an NFS server that other VMs mount from
  * new nodes:
    * 40, 32, or 28 cores
    * 8-9G per core
  * possible future configuration:
    * persistent head node VM with public IP address
      * cores? RAM?
    * 40 core, 384G VMs
  * cloud workloads:
    * present:
      * head node + 8x16 core VMs
      * upload_forcing nowcast+
      * make_forcing_links nowcast+
      * run_NEMO nowcast
      * watch_NEMO nowcast
      * concurrent:
        * make_forcing_links ssh
        * download_results nowcast
        * run_NEMO forecast
        * watch_NEMO forecast
      * concurrent:
        * head node + 8x16 + 5x16 core VMs
        * upload_forcing turbidity
        * make_ww3_wind_file
        * make_ww3_current_file
        * download_results forecast
        * make_forcing_links nowcast-green
        * run_NEMO nowcast-green
        * watch_NEMO nowcast-green
        * run_ww3 nowcast
        * watch_ww3 nowcast
        * download_wwatch3_results nowcast
        * run_ww3 forecast
        * watch_ww3 forecast
        * download_wwatch3_results forecast
      * download_results nowcast-green
    * possible future, without nowcast-blue:
      * could run on head node + 3x40 core VMs
      * upload_forcing nowcast+ turbidity
      * make_forcing_links nowcast+ turbidity
      * run_NEMO nowcast-green
      * watch_NEMO nowcast-green
      * concurrent:
        * make_forcing_links ssh
        * download_results nowcast-green
        * run_NEMO forecast
        * watch_NEMO forecast
      * concurrent:
        * make_ww3_wind_file
        * make_ww3_current_file
        * download_results forecast
      * run_ww3 nowcast
      * watch_ww3 nowcast
      * download_wwatch3_results nowcast
      * run_ww3 forecast
      * watch_ww3 forecast
      * download_wwatch3_results forecast


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 117k/63k, same/down from 117k/64k on 23apr
  * bynode jobs running/queued: 108/1086, down/up from 118/324 on 23apr
  * bycore jobs running/queued: 14579/1519, down from 16756/1984 on 23apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/30
    * b2 (<=12h) running/queued: 2/894
    * b3 (<=24h) running/queued: 36/8
    * b4 (<=72h) running/queued: 65/113
    * b5 (<=168h) running/queued: 2/42
  * Tall's y2014_late_gemlam is running; y2014_ops, y2015, y2016, y2017 are queued
  * Vicente's on def-allen has 2 job2 running
  * Jose has 1 job running
  * Camryn is running on interactive


##### Miscellaneous

* changed Reshapr installation on `nibi` from mamba to Pixi
  * removed mamba envs:
    * reshapr
    * team-dosser-qm
    * sbatch-test
  * removed miniforge3



#### Sat 25-Apr-2026

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 file unprocessed until ~10:41
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2022 took ~44h54m and finished at ~05:32
  * 2021 started at ~09:12



#### Sun 26-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2021 is ~68% at ~09:07



### Week 18

#### Mon 27-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2021 took ~34h30m and finished last night at ~19:43
  * 2020 started at ~08:45
* started experimenting with Sarracenia v3 (`sr3`)
  * `pixi init sr3`
  * `pixi add python amqp appdirs humanfriendly humanize jsonpickle psutil watchdog`
  * `pixi add --pypi metpx_sr3`
  * `pixi run sr3 status`
    * confirmed success of basic installation
    * created default config and state/logs files directories: `~/.config/sr3/` and `~/.cache/sr3/`
* `pixi run sr3 convert hrdps-continental-hpfx.conf`
  * fails with "[ERROR] root convert1 Invalid config hrdps-continental-hpfx.conf"
* copied `hrdps-continental-hpfx.conf` to `~/.config/sr3/subscribe/` and then
  `pixi run sr3 foreground subscribe/hrdps-continental-hpfx.conf` just worked
  * stopping it was very hard though
* I unthinkingly ran `sr3 cleanup` and killed the queue that production was using on `hpfx`
  * `crop_gribs 18` failed with 132 file unprocessed
    * recovery started at ~18:45
      * not elegant, but successful


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 120k/79k, up from 117k/63k on 24apr
  * bynode jobs running/queued: 118/257, up/down from 108/1086 on 24apr
  * bycore jobs running/queued: 11096/1111, down from 14579/1519 on 24apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/64
    * b2 (<=12h) running/queued: 2/15
    * b3 (<=24h) running/queued: 12/4
    * b4 (<=72h) running/queued: 104/129
    * b5 (<=168h) running/queued: 0/44
  * Vicente's on def-allen has 2 job2 running
  * Jose has 1 job running and several runs on 25apr
  * Tall's y2014_ops finished on 26apr; y2015, y2016, y2017 are queued


##### Dependency Updates

* Squash-merged dependabot PRs to update `GitPython` to 3.1.47 re: malicious hook installation anc
  command injection vulnerabilities
  * NEMO-Cmd
  * SalishSeaCmd
  * SalishSeaNowcast
  * AtlantisCmd



#### Tue 28-Apr-2026

Worked at ESB

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2020 ~75% done at ~09:00


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 127k/79k, up/same from 120k/79k on 27apr
  * bynode jobs running/queued: 121/268, up from 118/257 on 27apr
  * bycore jobs running/queued: 8812/3440, down/up from 11096/1111 on 27apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/65
    * b2 (<=12h) running/queued: 13/15
    * b3 (<=24h) running/queued: 15/5
    * b4 (<=72h) running/queued: 95/136
    * b5 (<=168h) running/queued: 0/43
  * Tall's y2015, y2016, y2017 are queued


##### XIOS

* email on xios-users list today points to new GitLab instance: https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios
  * also, XIOS has moved from SVN to Git
    * but the NEMO "get started" docs still reference SVN


##### NEMO-4.2

* read "getting started" docs:
  * docs about about `5.0.*` and migrating to it from `4.0.*` and `4.2.*;` nothing about `3.6`
  * NEMO 4.2.* needs XIOS>2.5 (XIOS2 trunk), but can use XIOS3 if `ln_tile = .false.` always, in which case
    build NEMO with `key_xios3`
  * `Psyclone` is being used in NEMO 5.0.* to "insert GPU offloading directives"
  * automatic arch file generation with `arch/build_arch-auto.sh`



#### Wed 29-Apr-2026

##### SalishSeaCast

* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2020 took ~32h48m finished at ~17:32 yesterday
  * 2019 started at ~09:25
* HRDPS 12Z forecast was delayed until ~10:30~
* continued experimenting with Sarracenia v3 (`sr3`):
  * copied `~/.config/sarra/default.conf` to `~/.config/sr3/default.conf`
  * added `topicPrefix v02.post` line to `~/.config/sr3/default.conf`
  * got `sr3 convert` to work by putting a copy of `hrdps-continental-hpfx.conf` into
    `~/.config/sarra/subscribe/`
    * not much difference in converted file:
      * `expire` global option moved to the top
      * snake case keywords were changed to dromedary case: e.g.
        * `queue_name` to `queueName`
      * `queueName` directive was repeated for some reason; deleted 1 instance
      * `acceptUnmatched False` directive was added to the end of the list of `accept` directives
        to reject any messages that aren't filtered by the accept/reject rules
    * changed the `queueName` to `q_anonymous.sr3.hrdps-continental-hpfx.UBC.SalishSeaCast`
  * confirmed that `pixi run sr3` and `/media/doug/warehouse/MEOPAR/sr3/.pixi/envs/default/bin/sr3`
    are equivalent
  * `sr3` seems to be very insistent on finding configs in `~/.config/sr3/subscribe/`
    * override options are:
      * `XDG_CONFIG_HOME` envvar; a bit clumsy:
        <!-- markdownlint-disable MD031 -->
        ```bash
        XDG_CONFIG_HOME=/media/doug/warehouse/MEOPAR \
          /media/doug/warehouse/MEOPAR/sr3/.pixi/envs/default/bin/sr3 show \
          subscribe/hrdps-continental-hpfx-v3
        ```
        <!-- markdownlint-enable MD031 -->
      * absolute path to config file - doesn't seem to work
    * config files **have** to be in a `subscribe/` sub-directory
    * symlinks from `SalishSeaNowcast/sarracenia/` seem to work

##### MOAD/docs

* updated XIOS forge.ipsl.fr addresses to https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios
* reverted work-around for cfconventions.org domain registration failure


##### Resilient-C

* email from Dave Straley @UBC-IT re: deployment of new OpenStack VM
  * can do, instead of migration
  * need specs (OS, # of CPU ram and disk space)
* present VM:
  * 2 cores
  * 2G RAM
  * 8G storage
  * Ubuntu 18.04.6


##### Miscellaneous

* logins to all Alliance clusters were blocked mid-afternoon due to a "security incident"



#### Thu 30-Apr-2026

Worked at ESB to attend AAPS spring general mtg

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* NEMO forecast2 run failed:
  * `ocean.output` says `step: indic < 0`
  * `solver.stat` shows `NaN` for `ssh2` at time step 19200241 (the first time step)
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2019 was ~56% complete at ~08:25; %74% at ~18:25
* NEMO nowcast-blue run failed:
  * `ocean.output` says `step: indic < 0`
  * `solver.stat` shows `NaN` for `ssh2` at time step 19198081 (the first time step)
  * plots from `output.abort.nc` show badness in Jervis Inlet
    * probably related to no obs for TheodosiaDiversion river
  * persisted 28apr obs for TheodosiaDiversion river to 29apr
  * use `upload_forcing` to restart automation


##### Miscellaneous

* AAPS spring general mtg
* phys ocgy seminar
* deleted what I could from `fir:/project/def-allen/`



## May
<!-- markdownlint-disable MD001 -->
#### Fri 1-May-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* no obs for TheodosiaDiversion river
  * persisted 28apr discharge to 30apr
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2019 took 42h48m and finished at ~04:12
  * 2018 started at ~07:40
* backfilled yesterday's forcing uploads:
  * `upload_forcing robot.nibi 2026-04-30`
  * `upload_forcing orcinus-nowcast-agrif 2026-04-30`
  * `upload_forcing optimum-hindcast 2026-04-30`
* started uploading forcing files from `skookum` to `fir` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/atmospheric/continental2.5/nemo_forcing/
  rsync -rltv hrdps_*.nc fir:/project/def-allen/SalishSea/forcing/atmospheric/continental2.5/nemo_forcing/
  cd /results/forcing/atmospheric/GEM2.5/ops/
  rsync -rltv ops_*.nc fir:/project/def-allen/SalishSea/forcing/atmospheric/GEM2.5/ops/
  ```
  <!-- markdownlint-enable MD031 -->


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 127k/83k, same/up from 127k/79k on 28apr
  * bynode jobs running/queued: 153/269, up from 121/268 on 28apr
  * bycore jobs running/queued: 5753/4661, down/up from 8812/3440 on 28apr
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 2/57
    * b2 (<=12h) running/queued: 10/13
    * b3 (<=24h) running/queued: 43/4
    * b4 (<=72h) running/queued: 98/138
    * b5 (<=168h) running/queued: 0/56
  * Tall's y2015, y2016, y2017 are queued


##### SalishSeaNowcast

* started work on fixing `make_runoff_file` so that it correctly handles missing obs for TheodosiaDiversion
  or TheodosiaBypass; PR#456
  * added a test to reproduce the issue that Susan identified in the #salishseacast channel
  * added code to drop data frame rows that contain NaNs for secondary river discharge
  * deployed branch to production for testing tomorrow


##### 2026 Bloomcast

* disabled cron job



#### Sat 2-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
  * `make_runoff_file` successfully patched Theodosia river discharge
* NEMO and wwatch3 forecast2 runs were successful
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2018 took ~39h33m and finished at ~23:13
* continued uploading forcing files from `skookum` to `fir` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/LiveOcean/boundary_conditions
  rsync -rltv LiveOcean_v201905_*.nc fir:/project/def-allen/SalishSea/forcing/LiveOcean/
  ```
  <!-- markdownlint-enable MD031 -->



#### Sun 3-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
  * `make_runoff_file` successfully patched Theodosia river discharge
* NEMO forecast2 run failed due to network issues on `arbutus`
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2017 started at ~08:05
* continued uploading forcing files from `skookum` to `fir` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/rivers
  rsync -rltv R202108Dailies_*.nc fir:/project/def-allen/SalishSea/forcing/rivers/
  cd /results/forcing/rivers/river_turb/
  rsync -rltv riverTurbDaily2_*.nc fir:/project/def-allen/SalishSea/forcing/rivers/river_turb/
  cd /results/forcing/sshNeahBay/obs/
  rsync -rltv rsync -rltv ssh_y20*d??.nc fir:/project/def-allen/SalishSea/forcing/sshNeahBay/obs/
  ```
  <!-- markdownlint-enable MD031 -->
* `crop_gribs 00` failed with `FileNotFoundError` in observer startup due to no directory to watch
  despite race condition mitigation code
  * rare issue that last occurred on 2-Mar-2026



### Week 19

#### Mon 4-May-2026

Dishika joined the group

##### SalishSeaCast

* no obs for TheodosiaDiversion river
  * `make_runoff_file` successfully patched Theodosia river discharge
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2017 stopped due to broken pipe at ~22:11
    * restart attempts at ~08:45 failed
      * `robot.nibi` key seems to be rejected
    * resumed using `nibi` instead of `robot.nibi`
* started uploading `nowcast-green.202211` results from `skookum` to `fir` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results2/SalishSea/nowcast-green.202111/
  rsync -rltv --relative 31dec17/ fir:/project/def-allen/SalishSea/nowcast-green.202111/
  rsync -rltv --relative *18/ fir:/project/def-allen/SalishSea/nowcast-green.202111/
  ```
  <!-- markdownlint-enable MD031 -->
* email to Venkat to set up a mtg about migrating to the new arbutus cloud


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 124k/79k, down/same from 127k/79k on 1may
  * bynode jobs running/queued: 163/190, up/down from 121/268 on 1may
  * bycore jobs running/queued: 6316/2294, down from 8812/3440 on 1may
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 4/29
    * b2 (<=12h) running/queued: 1/12
    * b3 (<=24h) running/queued: 16/5
    * b4 (<=72h) running/queued: 108/107
    * b5 (<=168h) running/queued: 34/37


##### Miscellaneous

* NEMO Canada seminar:
  * Patrick Famole, UVic, Modeling Future Arctic Ringed & Bearded Seals Habitat
    * seal life events, earth system model, Inuit communities and culture
  * Pouneh Hoshyar, UofA, High-Resolution Modelling of Labrador Current Eddies and
    Instability Processes in a 1/60° NEMO Configuration
* helped Becca sort out GitHub ssh host key issue on `fir`


##### SalishSeaNowcast

* finished fixing `make_runoff_file` so that it correctly handles missing obs for TheodosiaDiversion
  or TheodosiaBypass; PR#456 - squash-merged


##### Resilient-C

* sent email to Dave Straley @UBC-IT re: deployment of new OpenStack VM requesting:
  * 2 cores
  * 2G RAM
  * 8G storage
  * latest supported Ubuntu


##### salishsea-site

* uptime robot reported site down at ~16:15



#### Tue 5-May-2026

##### salishsea-site

* investigated downtime:
  * `pyramid.log` shows evidence of a DoS attack
  * recovery:
    * restart app failed due to abnormal termination
    * stopping `supervisord` was hard; had to use `pkill -9`
    * starting the app again failed, I think due to "address already in use"
    * shut down `supervisord` to let thing settle for a while
    * `sudo lsof -i :6543` revealed that it is `apache` that is holding the address


##### SalishSeaCast

* HRDPS 12Z forecast was delayed until ~10:30~
* no obs for TheodosiaDiversion river
* continued uploading `nowcast-green.202211` results from `skookum` to `fir` in `djl-nibi-xfer` `tmux` session:
  * interrupted at ~16:45 due to broken pipe; probably related to other network disruptions around the same time
  * resumed at ~09:20
    * failed with dis quota exceeded at ~09:52
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2017 finished at ~07:19
  * 2016 started at ~09:25
    * failed with broken pipe at ~13:55
    * restarted at ~17:40
* mtg w/ Venkat & Michael Tang re: arbutus migration set for Thu
* `grib_to_netcdf` seems to have stalled
  * lots of stall workers
  * restarted `log_aggregator` to no avail


##### Miscellaneous

* MOAD group mtg; see whiteboard
* helped Becca get set up on `fir`
  * yesterday's weirdness largely disappeared
  * file system seems a bit balky
  * XIOS-2 clone state may be suspect



#### Wed 6-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* message from Henryk says that `/results/` RAID is trying to rebuild
  * he will monitor its progress for a few hours, then reboot if necessary
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2017 started at ~09:25
    * failed with broken pipe at ~20:18
    * restarted at ~09:25
* Henryk rebooted `skookum` at ~13:57
* started getting all the things restarted at ~15:35:
  * started `tomcat` to bring ERDDAP up
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo su - tomcat
    /opt/apache-tomcat-10.1.40/bin/startup.sh
    ```
    <!-- markdownlint-enable MD031 -->
  * started website
    <!-- markdownlint-disable MD031 -->
    ```bash
    mamba activate /SalishSeaCast/salishsea-site-env
    supervisord --configuration /SalishSeaCast/salishsea-site/supervisord-prod.ini
    ```
    <!-- markdownlint-enable MD031 -->
  * started automation:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mamba activate /SalishSeaCast/nowcast-env
    supervisord --configuration /SalishSeaCast/SalishSeaNowcast/config/supervisord.ini
    ```
    <!-- markdownlint-enable MD031 -->
  * started workers to move forward:
    <!-- markdownlint-disable MD031 -->
    ```bash
    collect_weather 18 2.5km --backfill --backfill-date 2026-05-06
    crop_gribs 18 --backfill
    ```
    <!-- markdownlint-enable MD031 -->
  * backfilling:
    <!-- markdownlint-disable MD031 -->
    ```bash
    ping_erddap nowcast-green  # to index nowcast-green/04may26
    make_plots nemo nowcast-green research 2026-05-04
    make_plots wwatch3 forecast publish 2026-05-04
    ```
    <!-- markdownlint-enable MD031 -->
    * discovered that the log is full of lies:
      * no 04may 18Z HRDPS
      * no 05may Neah Bay ssh
      * no 04may runoff
        * mish-mash of most recent river discharge dates
        * no 04may discharge obs in `/SalishSeaCast/datamart/hydrometric/BC_*_hourly_hydrometric.csv` files
      * no 05may turbidity
      * no 05may LiveOcean
    <!-- markdownlint-disable MD031 -->
    ```bash
    crop_gribs 18 2026-05-04 --debug
    download_weather 18 2.5km 2026-05-04 --backfill --debug
    download_weather 00 2.5km 2026-05-05 --debug
    crop_gribs 00 2026-05-05 --backfill --debug
    download_weather 06 2.5km 2026-05-05 --debug
    crop_gribs 06 2026-05-05 --backfill --debug
    # no point in doing collect_river_data ECCC 2026-05-04 because there are no longer obs for that date
    get_onc_ctd SEVIP 2026-05-04
    get_onc_ctd SCVIP 2026-05-04
    get_onc_ferry TWDP 2026-05-04
    download_weather 12 2.5km 2026-05-05 --debug
    crop_gribs 12 2026-05-05 --backfill --debug
    collect_river_data USGS SkagitMountVernon 2026-05-04 --debug
    collect_river_data USGS SnohomishMonroe 2026-05-04 --debug
    collect_river_data USGS NisquallyMcKenna 2026-05-04 --debug
    collect_river_data USGS GreenwaterGreenwater 2026-05-04 --debug
    make_turbidity_file 2026-05-05 --debug
    collect_NeahBay_ssh 06 2026-05-05 --debug
    make_ssh_files nowcast 2026-05-05
    make_runoff_file v202108 2026-05-04
    make_live_ocean_files 2026-05-05
    grib_to_netcdf nowcast+ 2026-05-05
    upload_forcing nowcast+ 2026-05-05
    download_weather 18 2.5km 2026-05-05 --debug
    crop_gribs 18 2026-05-05 --backfill --debug
    download_weather 00 2.5km 2026-05-06 --debug
    crop_gribs 00 2026-05-06 --backfill --debug
    # wait for nowcast-green and wwatch3 forecast runs to finish
    download_weather 06 2.5km 2026-05-06
    crop_gribs 06 2026-05-06 --backfill
    download_weather 12 2.5km 2026-05-06
    # wait for forecast2 runs to finish
    crop_gribs 12 2026-05-06 --backfill
    ```
    <!-- markdownlint-enable MD031 -->



##### Miscellaneous

* Why the Trillium Cluster is Different; Ramses van Zon
  * ssh keys and mfa only for auth, no passwords
  * separate login nodes for cpu and gpu nodes; essentially 2 clusters
  * cpu scheduled by whole nodes only; changes how serial farming has to be done
    * strict 24h walltime limit
      * can submit 1 job from a previous one by doing ssh to a login node
    * no need to specify memory request; you get the whole node memory by default
  * interactive jobs:
    * best way it to use `debugjob` rather than `salloc`
    * limited to 1h
    * gives you a full node
    * doesn't count to fair-share
  * `$HOME` is read-only from compute nodes
  * `$HOME/links/` contains links to `/project/` etc. spaces
  * `/project/` is also read-only from compute nodes
  * `/scratch/` has hypothetical 25T quota; no purging yet
  * `/nearline/` aka HPSS
    * not mounted as a file system
    * accessed through HPSS scripts
    * very different to other system
  * login, data-move nodes, or globus for file transfers
  * openondemand for interactive work
    * deployed on old `niagara` nodes
* Solving 2D diffusion equation using MPI with Claude AI; Ge Baolai, Western
  * Claude performed like a senior researcher and professional programmer
  * Sonnet 4.6 model, unpaid account


##### Dependency Updates

* Squash-merged dependabot PRs to update `jupyterlab` to 4.5.7 re: 3 vulnerabilities
  * MoaceanParcels
  * SalishSeaTools
  * SOG-Bloomcast-Ensemble
  * erddap-datasets
* Squash-merged dependabot PRs to update `jupyter-server` to 2.18.0 re: 4 vulnerabilities
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * MoaceanParcels
  * erddap-datasets
* Squash-merged dependabot PRs to update `pip` to 26.1 re: untrusted functionality inclusion vulnerability
  * SalishSeaCast/docs
  * MoaceanParcels
  * SalishSeaTools
  * SOG-Bloomcast-Ensemble
  * cookiecutter-MOAD-pypkg
  * erddap-datasets
  * gha-workflows
  * MOAD/docs
  * Reshapr
  * SalishSeaNowcast
  * SalishSeaCmd
  * FUN
  * AtlantisCmd
  * salishsea-site
  * moad_tools
  * NEMO_Nowcast
  * SOG-Bloomcast


##### NEMO-Cmd

* Squash-merged monthly `update-pixi-lockfile` PR



#### Thu 7-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* 6may26 runs finished smoothly after I went to bed
* 8may26 runs are going as expected
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  time rsync -rltv --relative *16/ nibi:/project/rrg-allen/SalishSea/nowcast-green.202111/ ; date
  ```
  <!-- markdownlint-enable MD031 -->
  * 2016 restarted at ~09:35


##### Dependency Updates

* Squash-merged dependabot PRs to update `mistune` to 3.2.1 re: ReDoS vulnerability
  * MoaceanParcels
  * SalishSeaTools
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs
  * MOAD/docs
  * erddap-datasets
  * ECget
* Squash-merged dependabot PRs to update `gitpython` to 3.1.49 re: 8 vulnerabilities
  * SalishSeaNowcast
  * SalishSeaCmd
  * AtlantisCmd
* Squash-merged dependabot PRs to update `mako` to 1.3.12 re: Windows path traversal vulnerability
  * SalishSeaNowcast
  * salishsea-site
  * SOG-Bloomcast


##### Miscellaneous

* mtg w/ Venkat & Michael at ARC re: arbutus migration
  * 1st step is migration of existing VMs
    * I need to initiate ticket
  * they support the idea of a 96 core flavour, although it is not an existing option
  * the cloud is not configured with elasticity, so that idea of turning large VM(s) on and off
    might not provide the reliability of on-demand compute we need
  * there is now a CephFS package that supports mounting shared object storage on multiple VMs
    * user must manage file locking for writes, but I don't think that's an issue for our use case
  * they will investigate ONC's relationship with arbutus to figure out if we need an RPP or RAC In
    future years
* mtg w/ Dishika re: on-boarding
  * she has advanced faster than anyone I can recall



#### Fri 8-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2016 restarted at ~09:05


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 126k/85k, up from 124k/79k on 4may
  * bynode jobs running/queued: 34/415, down/up from 163/190 on 4may
  * bycore jobs running/queued: 11631/6637, up from 6316/2294 on 4may
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 3/85
    * b2 (<=12h) running/queued: 0/8
    * b3 (<=24h) running/queued: 8/55
    * b4 (<=72h) running/queued: 3/248
    * b5 (<=168h) running/queued: 20/32


##### Miscellaneous

* worked on `salish` & `skookum` replacement plan:
  * discussed storage with Susan and decided on (2 x 4 x 28T) + (1 x 5 x 28T) + (3 hot spares)
  * emailed Henryk for his thoughts on that storage plan
* helped Becca sort out run time-outs for 01jan18
* helped Tall with Pixi on `nibi`
  * VSCode needs to be in analysis repo clone and have Pixi Code extension installed for kernel selection
    to work


##### SalishSeaNowcast

* confirmed that issue re: pandas issue#49279 remains unresolved in `pandas<3.0.0`
* fixed another `FutureWarning`:
  > The 'delim_whitespace' keyword in pd.read_csv is deprecated and
  > will be removed in a future version. Use ``sep='\s+'`` instead
  * PR#460 - squash-merged and deployed to `skookum`


##### SalishSeaTools

* fixed failing tests; PR#195:
  * `test_nc_tools.test_time_origin_UTC_timezone()`:
    * Changed `dateutil.tz.tzutc()` to `datetime.timezone.utc` re: change in `arrow` to use `utc` from stdlib


##### 2x resolution SalishSeaCast

* continued work on 2xrez processing and verification notebooks:
  * dramatically improved the speed of the lons/lats hover text array calculation with the help of
    the PyCharm AI Assistant



#### Sat 9-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Greenwater river
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2016 finished in multiple attempts at ~10:35
  * 2015 started at ~10:45
* `robot.nibi` auth is working again
  * discovered that it has been working since 6may
  * backfilled `upload_forcing nowcast+` and `turbidity` for 4-5may



#### Sun 10-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2015 took 34h9m and finished at ~20:57


##### moad_tools

* updated milestone v25.2 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones
* started changing to use Pixi for package & env mgmt; PR#135
  * edit `pyproject.toml` to prepare:
    * change `license-files = { paths = ["LICENSE"] }` to `license-files = [ "LICENSE" ]`
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
    * got `default` and `midoss` environments
  * `pixi workspace platform add linux-64 osx-arm64 osx-64 win-64`
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes` to VCS
  * edit `envs/environment-user.yaml` to change to Python 3.14  hide `nodefaults` channel, `pip`,
    and `--editable ../`
  * `pixi import -e default --format conda-env envs/environment-user.yaml` to get minimal packages in
    `default` environment
  * `pixi install` created the env and the lock file
    * confirmed with `pixi list moad_tools`
    * add `.pixi.lock` to Git tracking
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
    * `pixi add "pandas<3.0.0"` to set pin re: other of our packages that require `pandas<3.0.0`
  * deleted `environment-user.yaml`
  * configured PyCharm:
    * `pixi add pixi-pycharm`
    * added `/media/doug/warehouse/MOAD/moad_tools/.pixi/envs/default` to `/home/doug/.conda/environments.txt`
    * set `conda` executable to output of `pixi run 'echo $CONDA_PREFIX/libexec/conda'`
    * renamed interpreter in PyCharm UI to `moad_tools:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly tomli`
    * `pixi workspace environment add test -f test --solve-group default`
    * `pixi add --feature test pytest pytest-cov pytest-randomly tomli --pinning-strategy semver`
    * `pixi add --feature test geopandas pytables rasterio shapely --pinning-strategy semver`
    * `pixi run -e test pytest` works
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`



### Week 20

#### Mon 11-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
  * checked real-time water level site: no information about data stream failure
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2014 started at ~08:50
* emailed Michael re: 2nd Narrows AIS/HADCP data stream failure since 24apr
  * he replied that there is no issue in the email interface; he will check with ONC re: instrument issues


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: portal is offline
  * bynode jobs running/queued: 15/364, down from 34/415 on 8may
  * bycore jobs running/queued: 16464/8376, up from 11631/6637 on 8may
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 4/8
    * b2 (<=12h) running/queued: 0/26
    * b3 (<=24h) running/queued: 1/31
    * b4 (<=72h) running/queued: 3/244
    * b5 (<=168h) running/queued: 7/75


##### Dependency Updates

* Squash-merged dependabot PRs to update `gitpython` to 3.1.50 re: remote code execution via hooks
  path injection vulnerability
  * NEMO-Cmd
  * SalishSeaCmd
  * AtlantisCmd
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `urllib3` to 2.7.0 re: sensitive headers forwarding vulnerability
  * cookiecutter-MOAD-pypkg
  * NEMO-Cmd
  * MOAD/docs
  * MoaceanParcels
  * SalishSeaTools
  * SalishSeaNowcast
  * salishsea-site
  * FUN
  * SalishSeaCast/docs
  * SalishSeaCmd
  * SOG-Bloomcast-Ensemble
  * Reshapr
  * NEMO_Nowcast
  * AtlantisCmd
  * erddap-datasets
  * cookiecutter-djl-pypkg
  * SOG-Bloomcast


##### gha-workflows

* created `pixi-lockfile-updater` reusable workflow
* added `update-pixi-lockfile` that uses it to update `gha-workflows`
  * ran it manually as a test
    * PR was created and `pixi.lock` changed but there was no diff
      * not sure if that's a bug, or a result of the lockfile already having been updated today
        and/or the workflow on GiThub using `Pixi=0.68.0` that has a new lockfile schema


##### Miscellaneous

* tried to help Becca with NEMO runs on `fir`
  * root cause is turbidity files and whatever the story with the special `riverTurbDaily201906_*.nc`
    files is



#### Tue 12-May-2026

Worked at ESB

Darren Hartono joined the group on a co-op term.

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2014 took 37h45m and finished at ~22:34
* uploaded special 201906 turbidity forcing files from `skookum` to `fir` in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/rivers/turbidity_201906/
  time rsync -rltv riverTurbDaily201906_y2018*.nc fir:/project/def-allen/SalishSea/forcing/rivers/river_turb/ ; date
  ```
  <!-- markdownlint-enable MD031 -->
* opened request for provisioning of new arbutus.cloud for `ctb-onc-allen` project
  * emailed Venkat & Michael to let them know I had done so


##### Miscellaneous

* MOAD group mtg; see whiteboard
* worked on `salish` & `skookum` replacement plan:
  * System76 quote from Sep-2024 is no longer available online:
    * a few details from email thread:
      * 1U dual-processor system with 32 total cores/64 threads Xeon processors
      * 512Gb DDR5 memory (expandable to 1TB)
      * 2x 2Tb SSD for OS
      * 4x 960Gb SSD for scratch (no expansion slots available)
      * RAID controller
      * redundant power supplies
  * added present machine specs and work load descriptions to spreadsheet



#### Wed 13-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* LiveOcean was delayed until 13:18
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2013 started at ~09:50


##### Miscellaneous

* read Pixi blog post about v7 lock file format
  * need to coordinate update w/ group because `Pixi<0.68.0` can't read v7 lock files


##### moad_tools

* continued changing to use Pixi for package & env mgmt; PR#194
  * added `pytest-cov` and `pytest-cov-html` tasks
    * added `omit = [ ".pixi/*", "src/*" ]` to `[tool.coverage.run]`
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports



#### Thu 14-May-2026

Worked at ESB for part of the day

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `crop_gribs 12` was delayed until ~10:30
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2013 was ~62% complete at ~08:45
* got notification from Alliance that `ctb-onc-allen` project has been provisioned on the new Arbutus cloud
  * confirmed that I can log in to web interface and see the project overview looking as expected
  * replied to email that I will continue migration on 1-Jun


##### moad_tools

* explored Python 3.11 and `rasterio` environment failure\
  * caused by `rasterio>=1.5.0` pin in Pixi manifest
  * `rasterio=1.5.0` dropped support for Python<=3.12
  * `rasterio` is used in `random_oil_spills` module
    * tests pass with Python 3.14 and rasterio 1.5.0
  * met w/ Susan to discuss
    * agreed that Python 3.11 support can be dropped
* continued changing to use Pixi for package & env mgmt; PR#194
  * dropped support for Python 3.11
  * added envs for Python 3.12 and 3.13 testing:
    * relax Python version in default env from `"3.14.*"` to `"*"`
    * `pixi add --feature py312 python=3.12`
    * `pixi workspace environment add test-py312 --feature py312 --feature test`
    * `pixi add --feature py313 python=3.13`
    * `pixi workspace environment add test-py313 --feature py313 --feature test`
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
    * `pixi add --feature py314 python=3.14`
    * `pixi workspace environment add test-py314 --feature py314 --feature test`
    * updated dev docs re: development using Python 3.14
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`
    * force lock file update here because it always gets out of sync here
  * added envs for Python 3.12, 3.13, and 3.14 testing without the MIDOSS dependencies installed:
    * `pixi add --feature test-py312-no-midoss python=3.12 pytest`
    * `pixi workspace environment add test-py312-no-midoss -f test-py312-no-midoss`
    * `pixi add --feature test-py312-no-midoss pytest --pinning-strategy semver`
    * confirmed that `pixi run -e test-py312-no-midoss pytest` works
    * `pixi add --feature test-py313-no-midoss python=3.13 pytest`
    * `pixi workspace environment add test-py313-no-midoss -f test-py313-no-midoss`
    * `pixi add --feature test-py313-no-midoss pytest --pinning-strategy semver`
    * `pixi add --feature test-py314-no-midoss python=3.14 pytest`
    * `pixi workspace environment add test-py314-no-midoss -f test-py314-no-midoss`
    * `pixi add --feature test-py314-no-midoss pytest --pinning-strategy semver`
    * `pixi task add -f test-py314-no-midoss pytest "pytest-no-midoss"` shortens the incantation to
      `pixi run pytest-no-midoss`
  * changed `pytest-no-midoss` workflow to use Pixi
    * force lock file update here because it always gets out of sync here
  * deleted `envs/environment-test-no-midoss.yaml`


##### Miscellaneous

* helped Camryn get her interactive dev jobs to use 1 node only on `nibi`
  * when the scheduler splits the jobs across nodes they fail with MPI errors
* helped Becca find `ops_*` atmospheric forcing files on `fir`
* met with Darren re: on-boarding
  * lots of questions, but no problems with following docs
* helped Tall with `salishsea combine`
  * his main problem is 2.1T of files stored on `/scratch/`
  * suggested that he temporarily use `/project/rrg-allen/atall/`
* met with Susan
  * first of weekly 1-on-1
  * agreed that legacy support for published work is special case, not routine
  * present policy of current - 2 versions for Python is good; Pixi probably allows for current - 1
  * discussed replacement of `skookum` and `salish`
    * agreed that machines have distinct use cases and both need to be replicated
  * discussed `nibi` scheduler issues; unclear what to do
* Phys Ocgy seminar:
  * PSF atlas conclusion
  * When Patagonian Fjords Breath



#### Fri 15-May-2026

Vacation

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2012 was ~62% complete at ~09:00


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 120k/81k, down from 126k/85k on 11may
  * bynode jobs running/queued: 16/391, down from 34/415 on 11may
  * bycore jobs running/queued: 19096/4268, up from 11631/6637 on 11may
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 3/12
    * b2 (<=12h) running/queued: 2/44
    * b3 (<=24h) running/queued: 4/36
    * b4 (<=72h) running/queued: 0/244
    * b5 (<=168h) running/queued: 7/55



#### Sat 16-May-2026

Vacation: YVR -> MRS

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* continued uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2012 was ~62% complete at ~09:00



#### Sun 17-May-2026

Vacation: Marseille Airport Hilton

##### SalishSeaCast

* no obs for TheodosiaDiversion river



### Week 21

#### Mon 18-May-2026

**Statutory Holiday** - Victoria Day

Vacation: Marseille Airport Hilton -> Arles

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Tue 19-May-2026

Vacation: Arles

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Wed 20-May-2026

Vacation: Arles

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Thu 21-May-2026

Vacation: Arles -> Pont du Gard Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Fri 22-May-2026

Vacation: Uzés & Pont du Gard Loop Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Sat 23-May-2026

Vacation: Pont du Gard -> Saint-Remy-de-Provence Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Sun 24-May-2026

Vacation: Saint-Remy-de-Provence -> Joucas Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river



### Week 22

#### Mon 25-May-2026

Vacation: Luberon Villages Loop Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Tue 26-May-2026

Vacation: Joucas -> Crillon-le-Brave Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* restarted uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2012 failed on 22dec12



#### Wed 27-May-2026

Vacation: Baumes Loop & Mont Ventoux Cycling

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* finished uploading `nowcast-green.202211` results from `skookum` to `nibi` in `djl-nibi-xfer` `tmux` session:
  * 2012 finished at ~00:46
  * all uploads done
    * need to move 2007-2011 to `/project/rrg-allen/`
    * need to delete restart and other files to reduce space used



#### Thu 28-May-2026

Vacation: Crillon-le-Brave -> Avignon

##### SalishSeaCast

* no obs for TheodosiaDiversion river


#### Fri 29-May-2026

Vacation: Avignon -> Marseille Airport Hilton

##### SalishSeaCast

* no obs for TheodosiaDiversion river


#### Sat 30-May-2026

Vacation: MRS -> YVR

##### SalishSeaCast

* no obs for TheodosiaDiversion river


#### Sun 31-May-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `make_turbidity_file` failed due to inconsistent hour value



## June

### Week 23

#### Mon 1-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* fixed permissions on `26sep12/` onward files on `nibi` that Vicente reported were not readable
  * they were inexplicably `rwx--S---`
* moved 2011 files from `/project/def-allen/` to `/project/rrg-allen/`
  * quite fast
* started uploading rest of 2011 `nowcast-green.202211` results from `skookum` to `nibi`
  in `djl-nibi-xfer` `tmux` session:
  <!-- markdownlint-disable MD031 -->
  ```bash
  # new rsync options to exclude all but results files
  time rsync -rltv --exclude-from rsync_excludes --relative *11/ \
    robot.nibi:/project/rrg-allen/SalishSea/nowcast-green.202111/ ; date
  ```
  <!-- markdownlint-enable MD031 -->
* deleted restart and other files to reduce space and file count used
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /project/rrg-allen/SalishSea/nowcast-green.202111/
  fd -e yaml -X rm
  fd -e txt -X rm
  fd SalishSeaNEMO.sh -X rm
  fd -e xml -X rm
  fd layout.dat -X rm
  fd namelist -X rm
  fd output -X rm
  fd -e stat -X rm
  fd std -X rm
  fd time.step -X rm
  fd xios_registry.bin -X rm
  fd restart -X rm
  ```
  <!-- markdownlint-enable MD031 -->


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 104k/60k, down from 120k/81k on 15may
  * bynode jobs running/queued: 84/582, down from 16/391 on 15may
  * bycore jobs running/queued: 4477/447, way down from 19096/4268 on 15may
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 1/147
    * b2 (<=12h) running/queued: 12/156
    * b3 (<=24h) running/queued: 0/24
    * b4 (<=72h) running/queued: 19/209
    * b5 (<=168h) running/queued: 52/36



#### Tue 2-Jun-2026

Worked at ESB

##### SalishSeaCast

* no obs for TheodosiaDiversion nor Snohomish river
* continued uploading rest of 2007-2011 `nowcast-green.202211` results from `skookum` to `nibi`
  in `djl-nibi-xfer` `tmux` session:
  * 2011 finished in 35h40m at ~23:01
* investigated why May month-average fields not on ERDDAP:
  * `make_averaged_dataset` worker did its job on 31may
  * no `ping_erddap` to trigger update: why?
    * seems we are relying on ERDDAP's routine dataset loading feature
    * `reloadEveryNMinutes` is set to 10080 = 1 week
    * did some graph requests to see if using the dataset triggers the update
      * not immediately...


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 117k/88k, up from 104k/60k on 1jun
  * bynode jobs running/queued: 88/696, up from 84/582 on 1jun
  * bycore jobs running/queued: 3632/2569, down/up from 4477/447 on 1jun
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 1/143
    * b2 (<=12h) running/queued: 0/286
    * b3 (<=24h) running/queued: 14/26
    * b4 (<=72h) running/queued: 17/207
    * b5 (<=168h) running/queued: 56/34


##### Miscellaneous

* worked on `salish` & `skookum` replacement plan:
  * looked at SSD storage re: possible scratch for `salish` replacement
    * largest at Memory Express is 8T for ~$3700
    * 4T for ~$1500
* MOAD group mtg; see whiteboard
* helped Jose figure out why his 2016? run was missing 29feb
  * he had `nn_leapy = 0` in his namelist
  * also talked about a cascading failure he had due to maybe bad metadata committed in hi `pixi.lock`
    file and problems with Pixi on `nibi` maybe due to async and threads exhaustion on a login node


##### Dependency Updates

* Squash-merged dependabot PRs to update `codecov-action` to 6.0.1 re: template injection vulnerability
  * gha-workflows
  * AtlantisCmd
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `idna` to 3.15 re: CVE-2026-45409 re: DoS vulnerability
  * salishsea-site
  * SalishSeaNowcast
  * FUN
  * MOAD/docs
  * SalishSeaCast/docs
  * SalishSeaCmd
  * SalishSeaTools
  * NEMO_Nowcast
  * MoaceanParcels
  * SOG-Bloomcast-Ensemble
  * Reshapr
  * NEMO-Cmd
  * AtlantisCmd
  * cookiecutter-MOAD-pypkg
* Squash-merged dependabot PRs to update `setup-pixi` to 0.9.6 re: feature & dependency updates
  * NEMO-Cmd
  * gha-workflows
  * AtlantisCmd



#### Wed 3-Jun-2026

Got COVID-19 spring vaccination

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* continued uploading rest of 2007-2011 `nowcast-green.202211` results from `skookum` to `nibi`
  in `djl-nibi-xfer` `tmux` session:
  * 2010 started at ~09:30
* investigated why May month-average fields not on ERDDAP:
  * still no auto-update
* `crop_gribs 12` failed at ~10:25 with 66 unprocessed files after 8h
  * 12Z files publication had not finished at 10:47
  * re-ran `crop_gribs 12` to catch remaining files as they appear
  * `collect_weather 12 2.5km` finished at 11:10
    * `crop_gribs 12` successfully handled the remaining fills, so killed it
  * ran `grib_to_netcdf nowcast+` to restart automation


##### Dependency Updates

* Squash-merged dependabot PRs to update `pre-commit` re: `black` 26.5.1
  * NEMO_Nowcast
  * SalishSeaCmd
  * SalishSeaNowcast
  * SOG-Bloomcast-Ensemble
  * erddap-datasets
  * NEMO-Cmd
  * salishsea-site
  * SalishSeaTools
  * Reshapr
  * cookiecutter-MOAD-pypkg
  * MoaceanParcels
  * gha-workflows
  * AtlantisCmd
  * moad_tools


##### Miscellaneous

* updated `khawla` PyCharm to 2026.1.2
* mtg w/ Susan:
  * what doing:
    * finishing `moad_tools` migration to Pixi
    * consolidating hindcast storage on `nibi`
      * move 2007-2009 from `def-allen` ASAP for Vicente's re-runs
  * help students:
    * Junqi:
      * rdps 10km
        * let him use an hrdps file rather than code as guide
        * will eventually need weights file
      * hrdps/ops/gem 2.5km
      * hrdps 1km
        * need a name: `hrdps1km`?
        * will need a weights file
  * new hardware
    * Budget: up to $100k
    * storage ideas:
      * 8T scratch drive in web server
        * hindcast:
        * symlinks for distant past
        * copies of files on RAID array for recent past
          * copies satisfies redundancy
        * replace files with symlinks as drive fills
      * 2 RAID 5 arrays:
        * each has 5 drives + hot spare
        * leaves 4 bays free to enable replacement with larger drives
        * 1 array for production and hindcast results storage: `/production/`
        * 1 array for research results: `/research/`
  * NEMO upgrade:
    * start with physics-only
    * get Michael's config running on `trillium`
    * discussed Git Submodules and symlinks for configs
      * prefer symlinks
        * need to test concept


##### SalishSeaCmd

* fixed tests re: Jose's changes to update modules for `narval`; PR#149


##### moad_tools

* continued changing to use Pixi for package & env mgmt; PR#194
  * added `docs` feature and env based on `environment-test.yaml`, `environment-rtd.yaml`, and recent
    updates in `MOAD/docs`
    * `pixi add --feature docs docutils=0.22.4 sphinx=9.1.0 sphinx-notfound-page=1.1.0`
    * `pixi add --feature docs sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature docs commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * `pixi workspace environment add docs --solve-group default -f docs`
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * deleted `envs/environment-rtd.yaml`
  * deleted `envs/environment-test.yaml`
  * updated `ModuleNotFoundError` messages in try/except blocks for modules that are only installed
    in the `midoss` environment with instructions to use `pixi run -e midoss ...`
  * deleted `envs/environment-midoss.yaml`



#### Thu 4-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `crop_gribs 00` failed at ~22:45 with 22 unprocessed files after 8h
  * `sarracenia` finished files collection at ~22:52
  * ran `crop_gribs 00 --backfill` at ~08:12
  * finished before 12Z files collection did, so automation shouldn't be disturbed
* moved 2007-2009 `*grid_[TUVW].nc` files from `/project/def-allen/` to `/project/rrg-allen/` on `nibi`
* deleted restart and other files to reduce space and file count used
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /project/rrg-allen/SalishSea/nowcast-green.202111/
  fd -e yaml -X rm
  fd -e txt -X rm
  fd SalishSeaNEMO.sh -X rm
  fd -e xml -X rm
  fd layout.dat -X rm
  fd namelist -X rm
  fd output -X rm
  fd -e stat -X rm
  fd std -X rm
  fd time.step -X rm
  fd xios_registry.bin -X rm
  fd restart -X rm
  ```
  <!-- markdownlint-enable MD031 -->
* continued uploading rest of 2007-2011 `nowcast-green.202211` results from `skookum` to `nibi`
  in `djl-nibi-xfer` `tmux` session:
  * 2010 stopped at ~93% after ~36h21m at ~21:54
* investigated why May month-average fields not on ERDDAP:
  * still no auto-update


##### SS-run-sets

* updated `nibi-example.yaml` to use `/project/rrg-allen/...` paths for restart files
  * cleaned up `/scratch` so that I could do a test run
  * test run succeeded
  * committed & pushed change


##### moad_tools

* finished changing to use Pixi for package & env mgmt; PR#194 - squash-merged
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pip pre-commit`
    * `pixi workspace environment add dev --solve-group default --feature dev`
    * `pixi add --feature dev black hatch pip pre-commit`  # to get version pins
    * `pixi add --feature dev pytest pytest-cov pytest-randomly tomli`
    * `pixi add --feature dev docutils=0.22.4 sphinx=9.1.0 sphinx-notfound-page=1.1.0`
    * `pixi add --feature dev sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature dev commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * `pixi add --feature dev geopandas pytables rasterio shapely`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
    * updated `/home/doug/.conda/environments.txt` to include `/media/doug/warehouse/MOAD/moad_tools/.pixi/envs/dev`
  * changed PyCharm to use `moad_tools:dev` interpreter/environment
  * removed `moad_tools-dev` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-midoss.yaml`
  * dropped `environment-dev.yaml`
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt` via `pip list`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * added `update-pixi-lockfile` GHA workflow based on reusable `pixi-lockfile-updater` workflow
  * updated API docs to `pixi run -e midoss ...`
  * added Pixi badges to README and dev docs
  * updated release process docs to use Pixi commands
* updated lock file to v7; PR#139 - squash-merged
* released v26.1
  * be sure to run `pixi update` after `hatch version` commands


##### Miscellaneous

* Phys Ocgy seminar: Anna-Marie Strehl, University of Bergen: "A long-term perspective on water-mass
  transformation in the Greenland Sea and implications for the Northern Overturning"
* updated Pixi on `khawla` to 0.7.1
* updated Pixi lock files to v7:
  * moad_tools
  * gha-workflows
  * NEMO-Cmd
  * SalishSeaCmd
  * SalishSeaCast/docs
  * MOAD/docs
  * SOG-Bloomcast-Ensemble
  * NEMO_Nowcast
  * AtlantisCmd
  * PythonNotes
  * Reshapr


##### gha-workflows

* Squash-merged `update-pixi-lockfile` PR



#### Fri 5-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `crop_gribs 12` stalled with 1 file left unprocessed at ~08:29
* investigated why May month-average fields not on ERDDAP:
  * all but chemistry auto-updated since yesterday
  * discussed w/ Susan and agreed that ~1w lag for updates is acceptable
* finished uploading rest of 2007-2011 `nowcast-green.202211` results from `skookum` to `nibi`
  in `djl-nibi-xfer` `tmux` session:
  * 2010 re-started at ~08:39; finished at ~13:13


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 89k/64k, down from 117k/88k on 2jun
  * bynode jobs running/queued: 69/398, down from 88/696 on 2jun
  * bycore jobs running/queued: 2406/824, down from 3632/2569 on 2jun
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 1/52
    * b2 (<=12h) running/queued: 4/72
    * b3 (<=24h) running/queued: 8/26
    * b4 (<=72h) running/queued: 14/212
    * b5 (<=168h) running/queued: 42/37


##### Dependency Updates

* Squash-merged dependabot PR to update `webob` to 1.8.10 re: open redirect vulnerability
  * salishsea-site



#### Sat 6-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* finished investigation of why May month-average fields not on ERDDAP:
  * chemistry auto-updated overnight



#### Sun 7-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* copied `/project/def-allen/SalishSea/forcing/` to `/project/rrg-allen/SalishSea/forcing/`


##### gha-workflows

* started looking at `zizmor` to audit/improve GHA workflows
  * installed with `pixi global install zizmor`
  * got expected complaints about "action not pinned to hash"
    * my own action use `@main`
    * `github-script@v9`
    * resolve by adding `# zizmor: ignore[unpinned-uses]`
  * credential persistence:
    * `pytest-with-coverage.yaml`
    * `sphinx-linkcheck.yaml`
  * no findings:
    * `auto-milestone-issue.yaml`
  * `auditor` persona complains about
    * overly broad permission by default on `id-token`
    * missing explanatory comments on permissions
  * updated `update-pixi-lockfile.yaml` to level that makes `auditor` persona happy



### Week 24

#### Mon 8-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* compared symlinks between `/results/forcing/` and `nibi:/project/rrg-allen/SalishSea/forcing/`
  * hampered by slow response from `/results`
    * sent a message to Henryk on Slack
      * he says that `/results` RAID is optimal
  * it appears that `rsync -rltv` follows symlinks to create copies of the linked files
* `make_plots wwatch3 forecast publish` failed with a DAP error from ERDDAP
  * perhaps another symptom of `/results` having trouble?


##### Miscellaneous

* answered Susan's questions about Dishika's analysis repo clone location:
  * docs are clear about putting it in `/ocean/$USER/MOAD/`
  * suggested new clone or `rsync` to fix the issue
* worked on `salish` & `skookum` replacement plan:
  * started writing spec doc on Google docs
  * max threads per core still seems to be 2
  * cores per socket have increased dramatically



#### Tue 9-Jun-2026

Worked at ESB

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Miscellaneous

* MOAD group mtg; see whiteboard
* worked on `salish` & `skookum` replacement plan:
  * continued writing spec doc on Google docs
  * Susan confirmed that funds must be spent by 30sep
* met w/ Grace to help here with her conda setup on `grinder`
  * root cause of her issue was that her `.bashrc` was somehow missing the conda setup incantation



#### Wed 10-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `crop_gribs 18` stalled with 1 unprocessed file
  * it will probably be killed by the reboot
* started evaluation of new `arbutus` deployment:
  * OS choices:
    * AlmaLinux 8-10: RHEL-ish
    * cirros: OpenStack mini-distro just for testing VMs
    * Debian 12-13
    * Fedora 42
    * Rocky 8-10: RHEL-ish
    * Ubuntu 22.05, 24.04, 25.04
  * no flavours even close to old `arbutus`
* Henryk did a therapeutic reboot of `skookum` at ~15:27
* started getting all the things restarted at ~15:32:
  * started `tomcat` to bring ERDDAP up
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo su - tomcat
    /opt/apache-tomcat-10.1.40/bin/startup.sh
    ```
    <!-- markdownlint-enable MD031 -->
  * started website
    <!-- markdownlint-disable MD031 -->
    ```bash
    mamba activate /SalishSeaCast/salishsea-site-env
    supervisord --configuration /SalishSeaCast/salishsea-site/supervisord-prod.ini
    ```
    <!-- markdownlint-enable MD031 -->
  * started automation:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mamba activate /SalishSeaCast/nowcast-env
    supervisord --configuration /SalishSeaCast/SalishSeaNowcast/config/supervisord.ini
    ```
    <!-- markdownlint-enable MD031 -->
  * start workers:
    <!-- markdownlint-disable MD031 -->
    ```bash
    crop_gribs 18 --backfill
    collect_weather 00 2.5km
    crop_gribs 00 --fcst-date 2026-06-11
    ```
    <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* increased inotify watches on `khawla` to keep PyCharm happy: `fs.inotify.max_user_watches = 1048576`
* installed `htop` on `khawla`
* help Dishika get `tensorflow` installed in her analysis env:
  * had to do `pixi workspace platform remove osx-64`
  * also had to do `pixi workspace platform remove win-64`
  * that still didn't work; figured out that `tensorflow` needs Python 3.12
  * she is going to build a new env for it


##### Dependency Updates

* Squash-merged dependabot PR to update `codecov-action` to 7.0.0 re: migration of codecov from
  Sentry to Harness
  * SalishSeaNowcast


##### SalishSeaNowcast

* updated `robot.nibi` forcing file paths to `/project/rrg-allen/...`; PR#467
  * deployed change to `skookum`
  * backfilled forcing uploads to `roboto.nibi` for 8-10jun



#### Thu 11-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Dependency Updates

* Squash-merged dependabot PRs to update `setup-pixi` to 0.9.6 re: feature & dependency updates
  * moad_tools
* Squash-merged dependabot PR to update `codecov-action` to 7.0.0 re: migration of codecov from
  Sentry to Harness
  * gha-workflows
  * AtlantisCmd
* Squash-merged dependabot PRs to update `idna` to 3.15 re: CVE-2026-45409 re: DoS vulnerability
  * cookiecutter-djl-pypkg
  * erddap-datasets
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `pip` to 26.1 re: untrusted functionality inclusion vulnerability
  * FUN
  * SalishSeaCast/docs
  * SOG-forcing


##### Miscellaneous

* worked on `salish` & `skookum` replacement plan:
  * finished writing draft spec doc on Google docs
    * passed it to Susan for comments
      * she came up with good server names: web: `tillicum` (Chinook for "family; friends") and
        compute: `mamook` (Chinook for "to do; to make")
    * shared it with the group in #general for comments
* Phys Ocgy seminar: Rich, History of Arctic Ocgy



#### Fri 12-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
  * no update on the wateroffice.gc.ca site about reason, still "due to operational issues"
* `download_live_ocean` timed out at 11:40
  * re-ran at 11:43
  * success at ~12:30


##### SalishSeaCmd

* started adding support for `rorqual` by delegating the initial work to Junie; PR#151
  * prompt:
    * Please create a plan to add support for a new HPC system called rorqual using the support for
      the system call fir as guidance. Please include updating the run.py and test_run.py modules in
      the plan.
    * got prompted to choose a model and switch from default Gemini-Fast to ChatGPT-3.5-codex
  * reviewed plan and changed 2 places where there was a choice of create a new test or parameterize
    an existing one to create new because that is consistent with the rest of the tests in the classes
  * asked Junie to implement the plan that it had written to a scratch .md file
    * after it did the edits, it stumbled on running the tests because I forgot to tell it to use
      `pixi run -e pytest ...`
    * that still didn't work because it needed the full path for my installed Pixi:
      `/home/doug/.pixi/bin/pixi run -e test pytest -k run_submit tests/test_run.py`
    * that enabled the agent to run tests, find errors, and fix them
  * code review:
    * had to move `rorqual` into alphabetical order in many places
    * agent missed adding `rorqual` to parameterizations of 3 tests in `TestRun`:
      * asked it to fix `test_run_separate_deflate()`, putting `rorqual` code in alphabetical order
        after `nibi`
      * `test_segmented_run_submits()` - I accidentally hit enter after just pasting the test method
        reference, and Junie fixed it as requested for `test_run_separate_deflate()` and re-ran tests
      * `TestExecute.test_execute_without_deflate()`
    * agent did an interesting hack for `TestBuildBatchScript.test_rorqual()`:
      * it ran `run._build_batch_script()` for `fir`, then for `rorqual`, then confirmed that the 2 calls
        generated identical results
      * I edited that code to make it similar to other tests where we check against the expected script,
        not a code-generated version
    * agent added `fir` and `rorqual` to `TestExecute.test_execute_with_deflate()` parameterization
      where I hadn't bothered to add `nibi` and `trillium`


##### `rorqual`

* started to set up to test `SalishSeaCmd` on `rorqual`
  * I had forgotten that I tested Pixi there in Dec-2025
  * updated Pixi to 0.70.2
  * deleted `NEMO-Cmd` clone
  * cloned repos:
    * `grid`
    * `SalishSeaCmd`
    * `SS-run-sets`
    * `tides`
    * `tracers`
    * `rivers-climatology`
    * `NEMO-3.6-code`
    * `XIOS-ARCH`
    * `XIOS-2`
  * installed `SalishSeaCmd`
    * Pixi complains:
      * WARN cache for Repodata at /home/dlatorne/.cache/rattler/cache/repodata is on a network/parallel
        filesystem (NFS/SMB/FUSE/BeeGFS/Lustre/GPFS/CephFS), redirected to /tmp/pixi-cache-dlatorne/repodata for
        this run. Set [cache.repodata] in config.toml or PIXI_CACHE_DIR to override, or [cache.netfs-redirect] =
        "never" to keep the original path.
  * created XIOS arch files:
    <!-- markdownlint-disable MD031 -->
    ```bash
      cd XIOS-ARCH/ALLIANCE/
      cp arch-GCC_NIBI.env arch-GCC_RORQUAL.env
      cp arch-GCC_NIBI.fcm arch-GCC_RORQUAL.fcm
      cp arch-GCC_NIBI.path arch-GCC_RORQUAL.path
    ```
    <!-- markdownlint-enable MD031 -->
  * built XIOS-2:
    * symlinked arch files
    * built took 1m56s
  * built NEMO SalishSeaCast config and REBUILD_NEMO:
    <!-- markdownlint-disable MD031 -->
    ```bash
      cd NEMO-3.6-code/NEMOGCM/ARCH/UBC_EOAS/
      cp arch-GCC_NIBI.fcm arch-GCC_RORQUAL.fcm
      module load StdEnv/2023 netcdf-fortran-mpi/4.6.1 perl/5.36.1
    ```
    <!-- markdownlint-enable MD031 -->
    * build took 55s
  * prepared 01mar23-11x32 test run
    * created `SalishSea/djl/v202111/rorqual-example.yaml` by copying and editing `nibi` file
    * checked forcing files:
      * atmospheric - good
      * rivers - good
      * river_turb - bad
      * sshNeahBay - bad
      * LiveOcean



#### Sat 13-Jun-2026

Dinner at Kristin & Kirk's

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### NEMO-4.2

* NEMO>=4.2.0 required XIOS2 trunk (>2.5)
* new home for XIOS: https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios
* NEMO>4.2.2 supports a `.env` file in its build system



#### Sun 14-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `make_turbidity_file` failed due to inconsistent hour values


##### `rorqual`

* investigated forcing files issue: "Cannot send after transport endpoint shutdown"
  * eventually checked status page: `/project` has been partially bad since 10jun;
    rebuild is expected to finish on 15jun



### Week 25

#### Mon 15-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `crop_gribs 18` stalled with 1 file unprocessed


##### `nibi`

* checked on `nibi`:
  * cores allocated/used: 130k/94k, up from 89k/64k on 5jun
  * bynode jobs running/queued: 126/308, up/down from 69/398 on 5jun
  * bycore jobs running/queued: 17320/3182, up from 2406/824 on 5jun
  * look at different bynode queues:
    * b1 (<=3h) running/queued: 0/50
    * b2 (<=12h) running/queued: 0/14
    * b3 (<=24h) running/queued: 15/24
    * b4 (<=72h) running/queued: 40/206
    * b5 (<=168h) running/queued: 71/16


##### Miscellaneous

* deleted no longer needed `/data/sallen/results/MEOPAR/fluxes/` files & dirs as part of clean-up
* created https://helpdesk.eoas.ubc.ca/tickets/ZXDN-0937-IISQ re: servers/storage upgrade
  * asked Henryk for meeting time on Tue or Wed


##### Reshapr

* updated test and docs re: Susan's change to `salish` cluster spec from "auto" memory to "64G"; PR#204
* added GHA workflow to update Pixi lockfile monthly; PR#205
  * based on `pixi-lockfile-updater.yaml` re-usable workflow
  * tests locked down `id-token` permission that `zizmor` flagged
    * workflow was successful with `permissions: {}` in main body; not need for `id-token` permission
      in job step


##### Dependency Updates

* Squash-merged dependabot PRs to update `tornado` to 6.5.6 re: out-of-bounds memory access vulnerability
  * Reshapr
  * ECget
  * MoaceanParcels
  * SalishSeaTools
  * SalishSeaNowcast
  * erddap-datasets
  * SOG-Bloomcast
* Squash-merged dependabot PR to update `pypdf` to 6.12.0 re: long runtime and high memory usage
  vulnerabilities
  * SalishSeaNowcast


##### `rorqual`

* continued to set up to test `SalishSeaCmd` on `rorqual`
  * checked forcing files - all good
  * uploaded restart files from `skookum` to `~/links/scratch/MEOPAR/results/28feb23/`
  * 1d run queued for 7m27s; amazingly high priority; finished in ~13m45s
* pushed:
  * example YAML file
  * NEMO arch file
  * XIOS-ARCH files
* squash-merged SalishSeaCmd PR#151



#### Tue 16-Jun-2026

Worked at ESB

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Miscellaneous

* MOAD group mtg; see whiteboard
* helped Becca understand output and restarts of her `fir` run
* `ubcsecure` wifi refused to connect
  * traced the problem to missing `DigiCert_Global_Root_CA.crt` file
    * fixed by manually downloading and copying into `/usr/share/ca-certificates/mozilla/`
    * old OS version issue?
* researched Globus vs `rsync`
  * Globus may be faster due to parallel channels
  * Globus may not handle symlinks and permissions
    * found a blog post about finalizing Globus transfers with `rsync` to synchronize metadata



#### Wed 17-Jun-2026

Worked at ESB for part of the day

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* expected LiveOcean outage did not happen


##### Miscellaneous

* met w/ Henryk to discuss upgrade plan for `skookum`, `salish` and storage arrays
  * reviewed spec document
  * lots of discussion; see spec document for comments and revisions
* help Dishika with Pixi environments for running `tensorflow` in notebooks and from scripts


##### gha-workflows

* started work on improvements recommended by `zizmor`; PR#105
  * locked down permissions in all workflows to prevent leakage of default permissions
  * added pragma comments to tell `zizmor` to ignore unpinned uses of our own reusable workflows


##### `arbutus` Migration

* created #arbutus-migration channel and invited Susan, Venkat & Michael



#### Thu 18-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `crop_gribs 06` failed with many `PrematureEndOfFileError` exceptions
  * it was still running at ~08:35 and the `skookum` command-line was sluggish
  * killed `crop_gribs 06`
  * nowcast automation was unaffected
  * issue appears to have been in one of the `06/018/` files
    * 06Z forecast is used only for forecast2 runs
    * decided to just ignore the whole mess and be thankful


##### Miscellaneous

* revised servers/storage upgrade doc based on yesterday's discussion with Henryk
  * added the hardware requirements summary section that he asked for
  * Henryk says that he has passed the requirements to the vendor
* UBC-DFO modeling meeting:
  * Hauke: 1km HRDPS
    * Kitimat model and obs
    * 1km has better topographic steering in inlets
    * little different in Hecate Strait
    * Michael says that ECCC may be planning to refine HRDPS to 1km resolution in light of 1km runs
      coming cancellation


##### gha-workflows

* continued work on improvements recommended by `zizmor`; PR#105
  * added explanatory comments to permissions items
  * added pragma comments to tell `zizmor` to ignore major version pins instead of hash pins on
    uses of GitHub actions as a reasonable trade-off between security and convenience
  * added `persist-credentials: false` to `actions/checkout` uses to potential exposure of secrets
    in forked PRs
  * mitigated potential code injection via template expansion vulnerability
  * added names to anonymous workflow jobs to improve readability in GHA UI
  * decided to ignore the `zizmor` recommendation to use `gh pr create` instead of
    `peter-evans/create-pull-request` because the former would require more script step, I think,
    whereas using the latter is fully debugged by the Pixi developers
* CodeQL analysis workflow failed when I merged the PR
  * figured out that the failure was due to `permission: {}` in the reusable workflow; that overrides
    the permissions provided from the caller workflows
    * added `zizmor: ignore[excessive-permissions]` pragma comments to reusable workflows with explanation
    * now the workflows work and `zizmor` is happy
* added `zizmor: ignore[superfluous-actions]` pragma comment to `pixi-lockfile-updater` workflow re:
  my decision to stick with `peter-evans/create-pull-request` instead of developing multiple `gh` commands
* ran `pixi run check` to confirm that all workflows are active


##### Dependency Updates

* Squash-merged dependabot PRs to update `tornado` to 6.5.7 re: credential leakage vulnerability
  * moad_tools
  * Reshapr
  * SalishSeaTools
  * ECget
  * SOG-Bloomcast-Ensemble
  * MOAD/docs
  * SalishSeaCast/docs
  * SalishSeaNowcast
  * MoaceanParcels



#### Fri 19-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river


##### Dependency Updates

* Squash-merged dependabot PRs to update `bleach` to 6.4.0 re: submit-triggered JS execution and
  indirect XSS vulnerabilities
  * ECget
  * SalishSeaCast/docs
  * SalishSeaTools
  * SOG-Bloomcast-Ensemble
  * MOAD/docs
  * MoaceanParcels
* Squash-merged dependabot PRs to update `cryptography` to 48.0.1 re: vulnerable statically linked
  OpenSSL library
  * Reshapr
  * SalishSeaTools
  * SalishSeaNowcast
  * moad_tools
  * salishsea-site
  * cookiecutter-MOAD-pypkg
* Squash-merged dependabot PRs to update `jupyter-server` to 2.20.0 re: XSS vulnerability
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * MoaceanParcels
* Squash-merged dependabot PR to update `pypdf` to 6.13.3 re: multiple vulnerabilities
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `jupyterlab` to 4.5.9 re: XSS vulnerability
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * MoaceanParcels


##### `arbutus` Migration

* legacy cloud flavour:
  * info from dashboard:
    * Flavor Name: nemo-c16-60gb-90-numa-test
    * Flavor ID: 04f95567-4329-4de8-879c-de65675f59a2
    * RAM: 60GB
    * VCPUs: 16 VCPU
    * Disk: 30GB
    * Ephemeral Disk: 90GB
  * we don't use the ephemeral disk
  * we use ~6.1G (21%) of 30G disk storage
* started discussion in #arbutus-migration to ask Venkat and Michael how to get a flavour on the new cloud
  * Michael asked me to send a request to cloud@tech.alliancecan.ca requesting compute flavours became
    added to our project, and for me to test `cb16-60gb-560`
    * compute flavours added
* imported `arbutus-cloud-ed25519-29sep23` public key via web interface
* reviewed and added security rules
  * defaults are ingress and egress for IPv4 and IPv6
  * added:
    * ingress for TCP port 22 (ssh) from any IPv4 or IPv6 address
    * IPv4 ingress for TCP ports 5556-5557 for `run_NEMO` and `watch_NEMO` workers from EOAS servers
    * IPv4 ingress for TCP ports 5570-5573 for `make_ww3_wind_file`, `make_ww3_current_file`, `run_ww3`,
      and `watch_ww3` workers from EOAS servers
* set up head node instance:
  * Details:
    * name: `nowcast0`
    * description: `SalishSeaCast system head node`
    * availability zone: Any
    * count: 1
  * Source:
    * boot source: image
    * create new volume: no
    * image: `Ubuntu-24.04-x64-2025-08`
  * Flavour: `cb16-60gb-560`
  * Network: `ctb-onc-allen-network`
  * Network Ports: none
  * Security Groups: `default`
  * Key Pair: `arbutus-cloud-ed25519-29sep23`
  * got internal IP address: 192.168.156.218
  * associated newly allocated public IP address: 134.87.9.24
* head node configuration:
    <!-- markdownlint-disable MD031 -->
  ```bash
    sudo apt update
    sudo apt upgrade
    sudo apt autoremove
    sudo shutdown -r now
    sudo timedatectl set-timezone America/Vancouver
    timedatectl status
    # git-2.43.0 was already installed
    sudo apt install -y gfortran g++
    sudo apt install -y libopenmpi-dev openmpi-bin
    sudo apt install libnetcdf-dev libnetcdff-dev netcdf-bin
    sudo apt install nco
    # m4-1.4.19 was already installed
    sudo apt install liburi-perl
    sudo apt install make cmake ksh mg
    # python-3.12.3 is part of the OS install
    # held off on NFS install until I investigate cephfs
  ```
  <!-- markdownlint-enable MD031 -->


##### SalishSeaNowcast

* improved GHA workflows based on recommendations from `zizmor`; PR#473 - squash-merged



#### Sat 20-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river
* `crop_gribs 12` stalled with 1 file unprocessed



#### Sun 21-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river


##### `arbutus` Migration

* set up shared persistent storage:
  * used web interface to create volume:
    * name: SalishSeaCast
    * description: Shared persistent storage for SalishSeaCast system
    * source: no source, empty volume
    * type: rbd1
    * size: 1024 GiB
    * zone: nova
    * group: no group
  * used web interface to attach volume to `nowcast0` at `/dev/vdc`
  * set up mount:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo lsblk -f  # confirms vdc exists
    sudo mkfs.ext4 /dev/vdc
    sudo mkdir /nemoShare
    sudo mount /dev/vdc /nemoShare
    sudo chown ubuntu:ubuntu /nemoShare
    mkdir /nemoShare/MEOPAR
    ```
    <!-- markdownlint-enable MD031 -->
* created `.bash_aliases`:
  <!-- markdownlint-disable MD031 -->
  ```bash
  alias lf="ls -ltr --full-time"
  alias rm="rm -i"
  ```
  <!-- markdownlint-enable MD031 -->
* installed Pixi
  * `curl -fsSL https://pixi.sh/install.sh | sh`
  * restarted shell
  * `pixi global install bat eza fd ripgrep`



### Week 26

#### Mon 22-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river
* no obs for Skagit river
* no obs for Nisqually river
* `crop_gribs 18` stalled with 1 file unprocessed


##### Resilient-C

* started setup of new VM on UBC OpenStack cloud:
  * confirmed that I can ssh to the VM from `smelt`:
    * `ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no <userid>@<ip-address>`
  * OS is `Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-88-generic x86_64)`
  * `falcon-sensor-bpf` is running under `root`, so UBC IT is taking care of CrowdStrike
  * set up an initial ssh config entry on `khawla`:
    <!-- markdownlint-disable MD031 -->
    ```ssh-config
    Host new-resilient-c-vm
      HostName <id-address>
      User <userid>
      PreferredAuthentications password
      PubkeyAuthentication no
      ProxyJump smelt
    ```
    <!-- markdownlint-enable MD031 -->
    * successfully did ssh from `khawla` to the VM via `smelt`
  * started updating deployment docs
  * created app administrator `sudo` user
  * created new `resilient-c_vm_ed25519` key pair
    * `ssh-keygen -t ed25519 -f ~/.ssh/resilient-c_vm_ed25519`
    * installed public key on VM
  * updated OS packages and rebooted
    <!-- markdownlint-disable MD031 -->
    ```bash
      sudo apt update
      sudo apt upgrade
      sudo shutdown -r now
    ```
    <!-- markdownlint-enable MD031 -->



##### Miscellaneous

* helped Dishika sort out her `tensorflow` installation so that it works with the rest of her `new-env`
  Pixi workspace that is inside her `analysis-dishika` repo


##### Hindcasts

* contributed to email conversation between Susan and Kate re: LiveOcean hindcast boundary condition
  files



#### Tue 23-Jun-2026

Worked at ESB

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river


##### Miscellaneous

* MOAD group mtg; see whiteboard
* UBC Faculty Pension Retirement Options zoom
  * Diana Almeida
  * defined contrib plan aka capital accumulation
  * balanced fund MER is 0.6%
  * pre-1993 contributions are non-locked in
  * locked in must be used for retirement income
  * can defer until 1-Dec of year that Susan turns 71; payments start the next year
  * FPP retirement option matrix link
  * plan income is taxable in the year that it is received
  * non-locked cash withdrawal incurs withholding tax
    * CRA treat it as return of contributions
  * annuities
    * contract with life insurance company
    * irrevocable
    * traditional annuity payment is fixed and determined by interest rate at time of purchase
    * variable payment life annuity (VPLA)
      * not tied to interest rates
      * invested in Balanced Fund
      * payments on 1st of month
      * choose 4% or 7% future rate of return
      * anniversary date is 1-Apr
      * 50/50 option: example of combining 4% and 7%
      * annual increases/decreases are cumulative
        * since 1996 4% has significantly outperformed
      * balanced fund long term investment & mortality experience is ~ 5.25% to 5.5%
    * RIF/LIF-type payments:
      * RIF for non-locked funds, has only min annual withdrawal
      * LIF for locked funds, has min & max annual withdrawals
      * LIF max is greater of stat percentage or previous year's return
    * annual report shows choices by other members
    * can transfer outside plans in or out
    * supplemental arrangement:
      * special between UBC & CRA
      * must take cash payments; can spread over up to 15 years
    * income splitting:
      * shift up to 50% of pension income to spouse in lower tax bracket
      * impacts federal income taxes only
      * make election each year
    * no post-retirement benefits
      * need to be in a plan to join
      * see emeritus college info
    * SunLife website has estimator tool
    * reimbursement of $750 for retirement counselling is a Faculty benefit


##### Dependency Updates

* Squash-merged dependabot PRs to update `cryptography` to 48.0.1 re: vulnerable statically linked
  OpenSSL library
  * FUN
  * SalishSeaCmd
  * AtlantisCmd
  * NEMO_Nowcast
  * NEMO-Cmd
  * cookiecutter-djl-pypkg
* Squash-merged dependabot PR to update `msgpack` to 1.2.1 re: out-of-bounds read or crash vulnerability
  * SalishSeaNowcast
  * Reshapr
  * MoaceanParcels
* Squash-merged dependabot PRs to update `actions/checkout` to 7 re: new features and dependency updates
  * SalishSeaNowcast
  * NEMO-Cmd
  * erddap-datasets
  * rwhite/numeric_2024
  * moad_tools
  * gha-workflows
  * AtlantisCmd
  * salishsea-site


##### `arbutus` Migration

* change to install `git` from ppa
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo add-apt-repository -y ppa:git-core/ppa
    sudo apt update
    sudo apt upgrade
    ```
    <!-- markdownlint-enable MD031 -->
* build XIOS-2:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir /nemoShare/MEOPAR/nowcast-sys/
    cd /nemoShare/MEOPAR/nowcast-sys
    git clone git@github.com:SalishSeaCast/XIOS-ARCH.git
    git clone git@github.com:SalishSeaCast/XIOS-2.git
    cd /nemoShare/MEOPAR/nowcast-sys/XIOS-2/arch
    ln -s ../../XIOS-ARCH/COMPUTECANADA/arch-GCC_ARBUTUS.fcm
    ln -s ../../XIOS-ARCH/COMPUTECANADA/arch-GCC_ARBUTUS.path
        cd /nemoShare/MEOPAR/nowcast-sys/XIOS-2
    ./make_xios --full --arch GCC_ARBUTUS --netcdf_lib netcdf4_seq --job 12
    ```
    <!-- markdownlint-enable MD031 -->
  * failed with `error: ‘uint32_t’ in namespace ‘std’ does not name a type; did you mean ‘wint_t’?`
    * https://bbs.archlinux.org/viewtopic.php?id=285729 suggests that this is a GCC-13 porting issue
      * https://gcc.gnu.org/gcc-13/porting_to.html
    * found `#include <cstdint>` commented out in `extern/remap/src/earcut.hpp` and enabled it
      * build succeeded
      * confirmed that `#include <cstdint>` is used in many places (especially in `extern/boost/`)
        * should be okay to commit `extern/remap/src/earcut.hpp` change to `main` branch that is used
          with `StnEnv/2023` GCC-12 on Alliance clusters



#### Wed 24-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river
* no obs for Greenwater river
* no obs for Nisqually river
* forecast2 run failed
  * no route to `nowcast9`
    * web dashboard says it stopped at 19:56 on 23jun
    * restarted at 09:53 on 24jun
    * remounted `/nemoShare/MEOPAR/`
* `crop_gribs 12` stalled with 1 file unprocessed


##### `fir`

* fixed absolute path symlinks that Becca found in `river_turb/`
  * also fixed `rivers/`, `LiveOcean/`, `sshNeahBay/`
  * checked `atmospheric/` and it was fine


##### `nibi`

* Tall confirmed that he has changed his forcing to use `/project/rrg-allen/`
  * deleted `/project/def-allen/SalishSea/forcing/`
    * found `forcing/atmospheric/GEM2.5/operational/FOR_TEPLO/` owned by `tjarnik`


##### Resilient-C

* continued setup of new VM on UBC OpenStack cloud:
  * created `resilient-c` group & user
    * set up `.bashrc` and `.ssh/`
  * installed `rsync`
  * uploaded deployment keys and copied them to `resilient-c` user
  * as `resilient-c` user:
    * clone app and data repos
      * had to re-add deployment keys to repos on GitHub
  * uploaded `Resilient-C-assets/`
  * installed Postgres
    * 24.04 version of Postgres is 16 in contrast to 10 on the old VM



#### Thu 25-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no obs for Fraser river


##### Resilient-C

* continued setup of new VM on UBC OpenStack cloud:
  * Postgres:
    * edited `provision/postgresql.conf` to:
      * change version from 10 to 16 in 4 places
      * change timezone value in 2 places to `America/Vancouver`
      * change locale in 4 places to `C.UTF-8`
    * copied aside `/etc/postgresql/16/main/pg_hba.conf` and `/etc/postgresql/16/main/postgresql.conf`
      and replaced them with files from `provision/`
    * restarted `postgresql` service
      * `sudo systemctl restart postgresql.service`
    * log is stored at `/var/log/postgresql/postgresql-16-main.log`
    * created `resilient-c` database
    * created `${RESILIENTC_APP}/sealinkd/private_credentials.py` file
  * Conda and env:
    * as `resilient-c` user:
      * installed and updated Miniconda3
      * created app environment
        * got Python 3.14.6
      * installed Resilient-C package in editable mode
      * set up the activate/deactivate hooks
  * loaded app database:
    * `python -m sealinkd.model.scripts.create_tables production.ini#sealinkd` produced 2 issues:
      * UserWarning: pkg_resources is deprecated as an API.
        * annoying, but not a show-stopper
      * `TypeError: URL.__new__() missing 1 required positional argument: 'query'` from `sqlalchemy`
        * change in `sqlalchemy>=2` to `URL.create()`
      * permission error
        * thought it was due to `sqlalchemy>=2` so reverted to Python=3.13 and sqlalchemy=1.4.54
          to no affect


##### Miscellaneous

* Phys Ocgy seminar: Marysa Lague on atmospheric water vapour in climate models


##### Atlantis

* team mtg:
  * Beth recommended `gdb`
  * Beth is using AI to analyze codebase to find typo bugs



#### Fri 26-Jun-2026

##### SalishSeaCast

* `collect_river_data 12 2.5km` was ~30m later than usual
* Fraser river obs resumed on 25jun
* no obs for TheodosiaDiversion river


##### Miscellaneous

* updated PyCharm on `khawla to 2026.1.3
* weekly mtg w/ Susan
* Slack huddle w/ Susan and Henryk re: `skookum` & `salish` replacement
  *


##### Resilient-C

* continued setup of new VM on UBC OpenStack cloud:
  * loaded app database:
    * permission issue seems to be a change that happened in Postgres 15:
      https://www.percona.com/blog/public-schema-security-upgrade-in-postgresql-15/
    * as `postgres` user in `psql`, after creating `resilient-c` user:
      * `ALTER ROLE "resilient-c" CREATEDB;`
    * `createdb` as `resilient-c` user
    * `load_risk_reduction_activities` produced many warnings:
        SAWarning: Object of type `RiskReductionActivity` not in session, add operation along 'LongTermStrategy.
        risk_reduction_activities' will not proceed (This warning originated from the Session 'autoflush' process,
        which was invoked automatically in response to a user-initiated operation. Consider using ``no_autoflush``
        context manager if this warning happened while initializing objects.)
  * set up `nginx`:
    * rsync-ed certs from old VM
    * set up `platform.resilientcoasts.ubc.ca`
  * started app
  * sent email to Dave asking him to update DNS for `platform.resilientcoasts.ubc.ca`


##### `arbutus` Migration

* build NEMO:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /nemoShare/MEOPAR/nowcast-sys
    git clone git@github.com:SalishSeaCast/NEMO-3.6-code.git
    cd /nemoShare/MEOPAR/nowcast-sys/NEMO-3.6-code/NEMOGCM/CONFIG/
    # edit arch file
    XIOS_HOME=/nemoShare/MEOPAR/nowcast-sys/XIOS-2 ./makenemo -m GCC_ARBUTUS -n SalishSeaCast_Blue
    cd /nemoShare/MEOPAR/nowcast-sys/NEMO-3.6-code/NEMOGCM/TOOLS/
    XIOS_HOME=/nemoShare/MEOPAR/nowcast-sys/XIOS-2 ./maketools -m GCC_ARBUTUS -n REBUILD_NEMO
    ```
    <!-- markdownlint-enable MD031 -->
  * failed with:
      /usr/bin/ld: /nemoShare/MEOPAR/nowcast-sys/XIOS-2/lib/libxios.a(xml_parser_decl.o):
      undefined reference to symbol
      '_ZNSt14basic_ifstreamIcSt11char_traitsIcEEC1ERKNSt7__cxx1112basic_stringIcS1_SaIcEEESt13_Ios_Openmode@@GLIBCXX_3.4.21'
      /usr/bin/ld: /usr/lib/gcc/x86_64-linux-gnu/13/libstdc++.so: error adding symbols: DSO missing from command line
    * moved `-lstdc++` from `%LDFLAGS` to `%XIOS_LIB` to get it after `-lxios`
      * build succeeded
* cloned more repos in preparation for a test run:
  * `grid`
  * `rivers-climatology`
  * `SalishSeaCmd`
  * `SS-run-sets`
  * `tides`
  * `tracers`



#### Sat 27-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### NEMO-Cmd

* changed `update-pixi-lockfile` to use reusable workflow; PR#160
* improved GHA workflows based on recommendations from `zizmor`; PR#161



#### Sun 28-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### SalishSeaCmd

* added `update-pixi-lockfile` workflow; PR#153
* improved GHA workflows based on recommendations from `zizmor`; PR#154


##### moad_tools

* added `sphinx-copybutton` support in docs; PR#145
  * use the following prompt to have Junie do most of the work:
    <!-- markdownlint-disable MD031 MD013 -->
    ```text
    Please develop a plan to integrate the sphinx-copybutton extension into the documentation to improve user experience by adding copy buttons to code blocks.

    I have created the sphinx-copybutton branch to use for this work.

    When I tell you to use the `pixi` command I mean for you to use `/home/doug/.pixi/bin/pixi`.

    You can use the command `pixi run docs` to check that the documentation builds without errors.

    The first step is to use pixi to add the `sphinx-copybutton` extension to the `docs` and `dev` environment. That will be one commit. Please stop after that commit for me to add a commit that updates the list of packages and versions we are using the the dev environment.

    The next step is to add the `sphinx-copybutton` extension to the Sphinx configuration in `docs/conf.py`. That will be another commit.

    After that, please add the following configuration settings for the extension:

      # -- Options for sphinx_copybutton extension ------------------------------

      copybutton_prompt_text = r">>> |\.\.\. |\$ |In \[\d*\]: | {2,5}\.\.\.: | {5,8}: "
      copybutton_prompt_is_regexp = True
      copybutton_line_continuation_character = "\\"
      # Add a `no-copybutton` class that can be used to suppress the copy button
      copybutton_selector = "div:not(.no-copybutton) > div.highlight > pre"

    That will be another commit.

    With those things done, we are ready to start editing the Sphinx `code-block::` directives in the `.rst` files. Please change all instances of `code-block:: bash` to `code-block:: console` and ensure that the commands in those blocks include a `$` prompt for clarity. That will be another commit.

    For command output examples that are typically contained in `code-block:: text` directives, please add `:class: no-copybutton` to the directive to suppress the copy button. This will be another commit.

    Please ask me how to handle any `code-block::` directives that you find for languages other than `bash` and `text`.
    ```
    <!-- markdownlint-enable MD031 MD013 -->



### Week 27

#### Mon 29-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### `arbutus` Migration

* created ed25519 key-pair for automation:
  * `ssh-keygen -t ed25519 -f ~/.ssh/SalishSeaCast-automation_ed25519 -C "SalishSeaCast-automation_ed25519 29jun26"`
  * `ssh-copy-id -i SalishSeaCast-automation_ed25519 new-arbutus.cloud`
* copied new key pair to old `arbutus`
* copied forcing trees from old to new `arbutus`
  * e.g. `rsync -rltv -e "ssh -i $HOME/.ssh/SalishSeaCast-automation_ed25519" sshNeahBay ubuntu@134.87.9.24:/nemoShare/MEOPAR/`
    * atmospheric files took all afternoon to copy


##### Resilient-C

* continued setup of new VM on UBC OpenStack cloud:
  * opened network support request at https://web.it.ubc.ca/forms/network/ to change A record for
    `platform.resilientcoasts.ubc.ca`


##### Atlantis

* reviewed Raisha's paper



#### Tue 30-Jun-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Miscellaneous

* changed permissions on some dirs in `/project/rrg-allen/SalishSea/nowcast-green.202111` that were
  `g-rx` rather than `g+rx`
* MOAD mtg; see whiteboard


##### `arbutus` Migration

* set up `nowcast-sys/runs/` directory
* installed `SalishSeaCmd`
* copied `nowcast-blue` runs results from old to new `arbutus`
  * `rsync -rltv -e "ssh -i $HOME/.ssh/SalishSeaCast-automation_ed25519" nowcast ubuntu@134.87.9.24:/nemoShare/MEOPAR/SalishSea/`
* created a YAML run description file to run `nowcast-blue/30jun26` on head node
  * `salishsea run` failed because `nowcast0` system is unknown
  * hacked `nowcast0` into `SalishSeaCmd`
  * 1x7 run failed with a segfault, because forcing files weren't correctly linked
  * added forcing file links
  * 1x7 run works: time steps, 10min-avg tide station output files, and 1h-avg `grid_[TUVW]` files
    * 1h40m52s without rebuild
  * 1x15 run:
    * stopped (probably out of memory) at ~15m; 539 time steps; on track for 55m33s
* for reference, today's `nowcast-blue` run took:
  * 21m15s for NEMO
  * 1m4s to rebuild and gather
* created key-pair for MPI: `ssh-keygen -t ed25519 -C ctb-onc-allen-mpi-nodes`
* set up compute node instance:
  * Details:
    * name: `nowcast1`
    * description: `SalishSeaCast system compute node`
    * availability zone: Any
    * count: 1
  * Source:
    * boot source: image
    * create new volume: no
    * image: `Ubuntu-24.04-x64-2025-08`
  * Flavour: `cb16-60gb-560`
  * Network: `ctb-onc-allen-network`
  * Network Ports: none
  * Security Groups: `default`
  * Key Pair: `arbutus-cloud-ed25519-29sep23`
  * got internal IP address: 192.168.156.26
* created `.ssh/config`
* installed MPI public key with `ssh-copy-id`
* compute node configuration:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo apt update
    sudo apt upgrade
    sudo apt autoremove
    sudo shutdown -r now
    sudo timedatectl set-timezone America/Vancouver
    timedatectl status
    sudo apt install -y gfortran g++
    sudo apt install -y libopenmpi-dev openmpi-bin
    sudo apt install -y libnetcdf-dev libnetcdff-dev netcdf-bin
    sudo apt install -y mg
    sudo apt install -y nfs-common
    ```
    <!-- markdownlint-enable MD031 -->
  * created `/nemoShare/MEOPAR/` mount point
* created `~/mpi_hosts` file
* set up NFS server on `nowcast0`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo apt install -y nfs-common nfs-kernel-server
    sudo mkdir -p /export/MEOPAR
    sudo mount --bind /nemoShare/MEOPAR /export/MEOPAR
    # add to /etc/fstab
    /nemoShare/MEOPAR   /export/MEOPAR  none  bind  0  0
    # add to /etc/exports
    /export        192.168.156.0/24(rw,fsid=0,insecure,no_subtree_check,async)
    /export/MEOPAR 192.168.156.0/24(rw,nohide,insecure,no_subtree_check,async)
    sudo systemctl daemon-reload
    sudo systemctl start nfs-kernel-server.service
    ```
    <!-- markdownlint-enable MD031 -->
* tried 3x10 run on 1 node with XIOS on head node:
  * failed with `ssh: connect to host 0.0.0.192 port 22: Connection timed out`
    * due to a typo: `-host 192.1689.156.218`
  * failed with `There are not enough slots available in the system to satisfy the 29 slots ...`
    * maybe `192.168.156.218` can't be both in `mpi_hosts` and given by `--host`?
  * tried 1x15 run on 2 nodes:
    * `mpirun -n 15 --hostfile /home/ubuntu/mpi_hosts ./nemo.exe : -n 1 --host 192.168.156.218 ./xios_server.exe`
      with only `192.168.156.26` in `mpi_hosts`
      * no go
    * `mpirun --host 192.168.156.26:15 ./nemo.exe : --host 192.168.156.218:1 ./xios_server.exe`
      * got time steps, 10m-avg tide stn files, and 1h-avg grid files
      * 49m13s; no rebuild
    * discovered that host file can contain node names
      * also, can control the node that XIOS runs on
      <!-- markdownlint-disable MD031 -->
      ```text
      nowcast1 slots=15 max-slots=16
      nowcast0 slots=1 max-slots=16
      ```
      <!-- markdownlint-enable MD031 -->
      * order seems to be important
      * launched run with `mpirun --hostfile /home/ubuntu/mpi_hosts --display-map -np 1 ./xios_server.exe : -np 15 ./nemo.exe`
        * 48m23s; no rebuild



## July

<!-- markdownlint-disable MD001 -->
#### Wed 1-Jul-2026
<!-- markdownlint-enable MD001 -->

**Statutory Holiday** - Canada Day

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### `arbutus` Migration

* created snapshot of `nowcast1` as `compute-cb16-60gb-560-30jun26`
* launched `nowcast2` VM
  * added it to `.ssh/config` and `~/mpi_hosts`
  * mounted `/nemoShare/MEOPAR/`
* tried 3x10 run on 2 compute nodes with XIOS on head node:
  * `mpirun --hostfile /home/ubuntu/mpi_hosts --display-map -np 1 ./xios_server.exe : -np 30 ./nemo.exe`
    * forgot to enable LPE
    * 26m55s
  * 3x11 with LPE
    * 23m27s
  * 4x9 run on 2 compute nodes with XIOS on head node:
    * 21m23s - equivalent to present arbutus.cloud production on 119 cores
* launched `nowcast3`
  * 5x12 run on 45 cores on 3 compute nodes with XIOS on head node:
    * 15m28s
* launched `nowcast4`
  * 5x17 run on 60 cores on 4 compute nodes with XIOS on head node:
    * 12m45s
  * 6x13 on 57 cores
    * 13m21s
* launched `nowcast5`
  * 6x18 run on 72 cores on 5 compute nodes with XIOS on head node:
    * 11m22s
  * 7x15 on 71 cores
    * 11m33s
  * 8x13 on 73 cores
    * 11m46s



#### Thu 2-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### `arbutus` Migration

* added ICMP rules for lots of UptimeRobot hosts to try to reestablish monitoring
  * have to add a rule per address unless they are clearly grouped in a contiguous block
  * made things a little cleaner by creating an `UptimeRobot` security group and putting the ICMP
    rules in it and adding it to `nowcast0`
* launched `nowcast6`
  * 8x16 run on 89 cores on 6 compute nodes with XIOS on head node:
    * failed with `PMIX ERROR: PMIX_ERR_NOT_SUPPORTED in file ../../../../../../src/mca/gds/shmem/gds_shmem.c at line 240`
      * suspect that this is due to `nowcast6` being on a different hypervisor shared memory default
      * for mpi messages is failing
    * solved with `export PMIX_MCA_gds=hash`
    * 10m56s
  * 9x15 on 90 cores:
    * tested `--mca gds hash` and it failed; ran with export
    * 10m29s
  * 10x13 on 85 cores:
    * tested `-x PMIX_MCA_gds=hash` and it failed; ran with export
    * 11m10s


##### NEMO-4.2

* got Globus link from Kate@UW for sharing test collection of new LiveOcean version (`cas7_t1_x11[a]b`)
  low-pass filtered boundary extraction files
  * successfully accessed Globus file manager on web via Alliance credentials
  * downloaded `ubc0_2012.10.07_2012.12.31.nc` to `khawla`
  * I can see how I could transfer the file to an Alliance cluster endpoint


##### Miscellaneous

* Phys Ocgy seminar; Margo White re: DOC



#### Fri 3-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* all hour 047 files from the HRDPS 00Z forecast were not processed by `crop_gribs`
  * recovery:
    <!-- markdownlint-disable MD031 -->
    ```bash
    crop_gribs 00 2026-07-03 --backfill --debug
    fd PT047H.grib2 -t f /results/forcing/atmospheric/continental2.5/GRIB/20260703/00/047 -X rm
    ```
    <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* updated PyCharm on `khawla` to 2026.1.4
  * did cleanup recommended by Toolbox to clear files from old versions
* helped Becca with Pixi and apparent file system stability issue on `fir`


##### `arbutus` Migration

* wrote update in #arbutus-migration channel
  * asked Michael or Venkat to get me a VMs-hypervisor mapping
* launched `nowcast7`
  * 8x19 run on 104 cores on 7 compute nodes with XIOS on head node:
    * 10m33s
  * 9x17 on 98 cores:
    * 9m54s
  * 10x17 on 103 cores:
    * 9m24s
  * 11x15 on 100 cores:
    * 9m45s
* launched `nowcast8`
  * 10x20 run on 119 cores on 8 compute nodes with XIOS on head node:
    * 8m59s
  * 11x18 on 117 cores:
    * 9m92
  * 12x16 on 116 cores:
    * 9m15s


##### SalishSeaNowcast

* started adding `sphinx-copybutton` support in docs; PR#476
  * used Junie to standardize to code block syntax from literal blocks
  * used Junie to add copy button support via similar prompt to the one for `moad_tools`
    * SalishSeaNowcast doesn't use Pixi yet



#### Sat 4-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Sun 5-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* `upload_forcing orcinus` failed due to name resolution failure


##### SalishSeaNowcast

* finished adding `sphinx-copybutton` support in docs; PR#476; squash-merged
  * reviewed rendered docs



### Week 28

#### Mon 6-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no forecast2 runs:
  * investigation:
    * lots of stalled workers:
      * `make_ssh_files forecast2`
      * `grib_to_netcdf forecast2`
      * `ping_erddap SCVIP-CTD`
      * `ping_erddap SEVIP-CTD`
      * `ping_erddap TWDP-ferry`
      * `download_live_ocean`
      * `make_ssh_files nowcast`
      * `grib_to_netcdf nowcast+`
    * worried that `/results/` was misbehaving, but `ls` is nominal
    * maybe `log_aggregator` stalled after 08:41:42,902
      * restarted `log_aggregator` at ~09:28
        * no affect
    * tried to kill `ping_erddap SEVIP-CTD`
      * even `kill 9` failed
    * stalled workers are all in `D` state
    * tried to run `make_ssh_files nowcast` and it got stuck too
    * sent Slack message to Henryk
      * he reports that the `/results` RAID is 38% through rebuilding and wants to wait for it to
        finish before rebooting
* Henryk did a therapeutic reboot of `skookum` at ~12:45
* started getting all the things restarted at ~15:20:
  * started `tomcat` to bring ERDDAP up
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo su - tomcat
    /opt/apache-tomcat-10.1.40/bin/startup.sh
    ```
    <!-- markdownlint-enable MD031 -->
  * started website
    <!-- markdownlint-disable MD031 -->
    ```bash
    mamba activate /SalishSeaCast/salishsea-site-env
    supervisord --configuration /SalishSeaCast/salishsea-site/supervisord-prod.ini
    ```
    <!-- markdownlint-enable MD031 -->
  * started automation:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mamba activate /SalishSeaCast/nowcast-env
    supervisord --configuration /SalishSeaCast/SalishSeaNowcast/config/supervisord.ini
    ```
    <!-- markdownlint-enable MD031 -->
* recovery:
  * HRDPS 18Z files started flowing as soon as I started `sarracenia` client
  * started `collect_weather 18 2.5km` and `crop_gribs 18` to process as many files as possible as they arrive
  * discovered that none of 00Z, 06Z, or 12Z files were stored
    * backfilled 00Z weather:
      <!-- markdownlint-disable MD031 -->
      ```bash
      crop_gribs 00 2026-07-06 --debug
      download_weather 00 2.5km --backfill --debug
      ```
      <!-- markdownlint-enable MD031 -->
  * most river discharges were not stored; exceptions are those not stored on `/results`:
    * Capilano
    * Englishman
    * Fraser
  * none of the other forcing nor obs that follow on from `collect_weather 06 2.5km` were stored
    * backfilled 06Z weather:
      <!-- markdownlint-disable MD031 -->
      ```bash
      crop_gribs 06 2026-07-06
      download_weather 06 2.5km --backfill
      ```
      <!-- markdownlint-enable MD031 -->
  * skipped forecast2 runs
    * backfilled 12Z weather and nowcast/forecast runs:
      <!-- markdownlint-disable MD031 -->
      ```bash
      crop_gribs 12 2026-07-06
      download_weather 12 2.5km --backfill
      ```
      <!-- markdownlint-enable MD031 -->
  * fixed remaining HRDPS 18Z files


##### `arbutus` Migration

* Michael told me that I can query VM-hypervisor mapping with OpenStack CLI:
  * `openstack server show <INSTANCE ID> | grep hostId`
  * OpenStack CLI is available on conda-forge as `python-openstackclient`



#### Tue 7-Jul-2026

Worked at ESB

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Miscellaneous

* started work on creating weights file for CaSR atmospheric forcing files for Junqi:
  * found work journal 4oct24 and 6oct24 notes re: weights file for sss150
    * they refer to 23mar23 work journal notes and
      https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/nemo-forcing/atmospheric.html#creating-new-weights-files
* MOAD group mtg; see whiteboard
* group "lunch" at Rain or Shine to celebrate 4 or 5 recently published papers


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `setup-pixi` to 0.10.0 re: dependency & post-clean updates
  * gha-workflows
  * AtlantisCmd
  * moad_tools
* Squash-merged `update-pixi-lockfile` PRs
  * moad_tools
  * NEMO-Cmd
  * SalishSeaCmd



#### Wed 8-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### SalishSeaNowcast

* started changing to use Pixi for package & env mgmt; PR#477
  * no need to edit `pyproject.toml` to prepare:
    * Pixi is happy with `license = { file = "LICENSE" }`
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
  * `pixi workspace platform add linux-64 osx-arm64 osx-64 win-64`
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes` to VCS
  * edit `envs/environment-prod.yaml`
    * hide `nodefaults` channel
    * hide `pip`
    * pin `pandas<3.0.0`
    * pin `python=3.14`
    * change `sysrsync` from a `pip` dependency to `conda-forge`
  * `pixi import -e default --format conda-env envs/environment-prod.yaml` to get minimal packages in
    `default` environment
  * add `hatch` config to allow installation of SalishSeaCast and MOAD packages from GitHub:
    <!-- markdownlint-disable MD031 -->
    ```toml
    [tool.hatch.metadata]
    allow-direct-references = true
    ```
    <!-- markdownlint-enable MD031 -->
  * add SalishSeaCast and MOAD packages:
    * `pixi add --pypi --git https://github.com/43ravens/NEMO_Nowcast.git NEMO_Nowcast`
    * `pixi add --pypi --git https://github.com/UBC-MOAD/moad_tools.git moad_tools`
    * `pixi add --pypi --git https://github.com/UBC-MOAD/Reshapr.git Reshapr`
    * `pixi add --pypi --git https://github.com/SalishSeaCast/tools.git --subdir SalishSeaTools SalishSeaTools`
    * `pixi add --pypi --git https://github.com/SalishSeaCast/NEMO-Cmd.git NEMO-Cmd`
    * `pixi add --pypi --git https://github.com/SalishSeaCast/SalishSeaCmd.git SalishSeaCmd`
  * `pixi install` created the env and the lock file
    * confirmed with:
      * `pixi list --fields name,version,build,size,kind,source,url nemo`
      * `pixi list --fields name,version,build,size,kind,source,url tools`
      * `pixi list --fields name,version,build,size,kind,source,url reshapr`
      * `pixi list --fields name,version,build,size,kind,source,url salishsea`
    * add `.pixi.lock` to Git tracking
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
    * `pixi add "pandas<3.0.0"` to restore pin re: issue#179
  * configured PyCharm:
    * set `conda` executable to `/home/doug/miniforge-pypy3/condabin/conda`
    * added `/media/doug/warehouse/MEOPAR/SalishSeaNowcast/.pixi/envs/default` to `/home/doug/.conda/environments.txt`
    * renamed interpreter in PyCharm UI to `salishsea-nowcast:default`
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-httpx pytest-randomly tomli`
    * `pixi workspace environment add test -f test --solve-group default`
    * `pixi upgrade --feature test pytest pytest-cov pytest-httpx pytest-randomly tomli`  # to get version pins
    * `pixi run -e test pytest` works
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * added `omit = [ ".pixi/*", "src/*" ]` to `[tool.coverage.run]`
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
    * `pixi add --feature py314 python=3.14`
    * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`
    * checked workflow with `zizmor --persona auditor`
    * force lock file update here because it always gets out of sync here
  * added `docs` feature and env based on `environment-test.yaml`, `environment-rtd.yaml`, and recent
    updates in `MOAD/docs`
    * `pixi add --feature docs docutils=0.22.4 sphinx=9.1.0 sphinx-copybutton=0.5.2 sphinx-notfound-page=1.1.0`
    * `pixi add --feature docs sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature docs commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * `pixi workspace environment add docs --solve-group default -f docs`
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
    * checked workflow with `zizmor --persona auditor`
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * deleted `envs/environment-rtd.yaml`
  * deleted `envs/environment-test.yaml`
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pip pre-commit`
    * `pixi workspace environment add dev --solve-group default --feature dev`
    * `pixi upgrade --feature dev black hatch pre-commit`  # to get version pins
    * `pixi add --feature dev pytest pytest-cov pytest-httpx pytest-randomly tomli`
    * `pixi add --feature dev docutils=0.22.4 sphinx=9.1.0 sphinx-copybutton=0.5.2 sphinx-notfound-page=1.1.0`
    * `pixi add --feature dev sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature dev commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
    * add task to run pytest-xdist:
      * `pixi task add -f dev pytest "pytest -n6 --randomly-seed=last"`
    * updated `/home/doug/.conda/environments.txt` to include `/media/doug/warehouse/MOAD/Reshapr/.pixi/envs/dev`
  * changed PyCharm to use `salishsea-nowcast:dev` interpreter/environment
  * removed `salishsea-nowcast-dev` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * dropped `environment-dev.yaml`
  * moved `requirements.txt` from `envs/` to top level directory and deleted `envs/`
  * added task to update `requirements.txt` via `pip list`
    * `pixi task add -f dev update-reqs "python -m pip list --format=freeze >> requirements.txt"`
  * dropped `environment-linkcheck.yaml`



#### Thu 9-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Miscellaneous

* Vivaldi failed to lauch after routine OS packages upgrade
  * `vivaldi-stable --no-sandbox` shows `libc.so.6: version GLIBC_ABI_DT_RELR' not found`
    * Gemini says that's due to my OS version being 22.04
* decided to stop delaying upgrade to 24.04 and COSMIC
  * PPAs:
    * https://downloads.1password.com/linux/debian/amd64
    * https://repo.vivaldi.com/stable/deb
    * https://packages.microsoft.com/repos/code
    * https://ppa.launchpadcontent.net/git-core/ppa/ubuntu
  * did backups to `lizzy` and `smelt`
  * did terminal upgrade:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo apt update
    sudo apt full-grade
    pop-upgrade recovery upgrade from-release
    pop-upgrade release upgrade
    ```
    <!-- markdownlint-enable MD031 -->
    * `pop-upgrade recovery upgrade from-release` stalled
      * forced reboot, repeated it, and it finished instantly
    * `pop-upgrade release upgrade`
      * got stuck in boot process on `plymouth-quit.service`
      * after a bunch of false starts, got the recovery partition to finish the install
    * had to re-install several 3rd party apps:
      * `1password` via PPA
      * VSCode via `.deb` package download
      * Vivaldi via `.deb` package download
      * `multimc` via `.deb` package download
      * `openjdk-21-jre-headless` for Minecraft
    * `rescuetime` no longer works on Linux
    * Minecraft performance:
      * solid 100 fps without shaders on Intel graphics
      * can use right-click to launch on Nvidia graphics
        * 50 fps with Complementary shaders



#### Fri 10-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### Miscellaneous

* continued tweaking COSMIC setup:
  * tried to improve notification display time by creating files in
    `.config/cosmic/com.system76.CosmicNotifications/v1/`
    * ref: https://github.com/pop-os/cosmic-notifications/issues/138
  * re-installed `sshfs`
* continued work on creating weights file for CaSR atmospheric forcing files for Junqi:
  * found work journal 4oct24 and 6oct24 notes re: weights file for sss150
    * they refer to 23mar23 work journal notes and
      https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/nemo-forcing/atmospheric.html#creating-new-weights-files
  * confirmed that `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    executable is built and looks correctly linked
  * created symlinks in `grid/` required to run `get_weight_nemo`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /data/dlatorne/MEOPAR/grid/
    ln -sf /ocean/jqiu/CaSR/CaSR_y2023m03d01.nc atmos.nc
    ln -sf bathymetry_202108.nc bathy_meter.nc
    ```
    <!-- markdownlint-enable MD031 -->
  * copied namelist and symlinked it to the file name that `get_weight_nemo` expects:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cp ../namelist.get_weight_nemo.hrdps namelist.get_weight_nemo.CaSR
    ln -s namelist.get_weight_nemo.CaSR namelist
    ```
    <!-- markdownlint-enable MD031 -->
  * generated weights file with:
    `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    * that creates `met_gem_weight.nc`
  * cleaned up weights file with `tools/I_ForcingFiles/Atmos/ImproveWeightsFile.ipynb`
    * stored resulting file as `/data/dlatorne/MEOPAR/grid/weights-CaSR_202108.nc`


##### `rorqual`

* Tall discovered that the uploaded forcing files end on 31dec24
  * confirmed for:
    * `rivers/`
    * `river_turb/`
    * `sshNeahBay/obs/`
    * `LiveOcean/`
    * `atmospheric/continental2.5/nemo_forcing/`
  * uploaded 2025 forcing files from `skookum` to `rorqual` in `djl-xfer` `tmux` session:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /results/forcing/atmospheric/continental2.5/nemo_forcing/
    time rsync -rLtv hrdps_y2025*.nc \
      rorqual:/project/def-allen/SalishSea/forcing/atmospheric/continental2.5/nemo_forcing/
    cd /results/forcing/LiveOcean/boundary_conditions/
    time rsync -rLtv LiveOcean_v201905_y2025*.nc rorqual:/project/def-allen/SalishSea/forcing/LiveOcean/
    cd /results/forcing/rivers
    time rsync -rLtv R202108Dailies_y2025*.nc rorqual:/project/def-allen/SalishSea/forcing/rivers/
    cd /results/forcing/rivers/river_turb/
    time rsync -rLtv riverTurbDaily2_y2025*.nc rorqual:/project/def-allen/SalishSea/forcing/rivers/river_turb/
    cd /results/forcing/sshNeahBay/obs/
    time rsync -rLtv rsync -rltv ssh_y2025*.nc rorqual:/project/def-allen/SalishSea/forcing/sshNeahBay/obs/
    ```
    <!-- markdownlint-enable MD031 -->


##### `trillium`

* Susan wants 2008 forcing files on `trillium`:
  * uploaded 2008 forcing files from `skookum` to `trillium` in `djl-xfer` `tmux` session:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /results/forcing/atmospheric/GEM2.5/gemlam/
    time rsync -rLtv gemlam_y2008*.nc \
      trillium-dtn1:/project/def-allen/SalishSea/forcing/atmospheric/GEM2.5/gemlam/
    cd /results/forcing/NEP36/
    time rsync -rLtv NEP_v202209_y2008*.nc trillium-dtn1:/project/def-allen/SalishSea/forcing/NEP36/
    cd /results/forcing/rivers
    time rsync -rLtv R202108Dailies_y2008*.nc trillium-dtn1:/project/def-allen/SalishSea/forcing/rivers/
    cd /results/forcing/rivers/turbidity_est/
    time rsync -rLtv riverTurbEst201909_y2008*.nc \
      trillium-dtn1:/project/def-allen/SalishSea/forcing/rivers/river_turb/
    cd /results/forcing/sshNeahBay/obs/
    time rsync -rLtv ssh_y2008*.nc \
      trillium-dtn1:/project/def-allen/SalishSea/forcing/sshNeahBay/obs/
    ```
    <!-- markdownlint-enable MD031 -->



#### Sat 11-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river



#### Sun 12-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river



### Week 29

#### Mon 13-Jul-2026

##### SalishSeaCast

* no obs for TheodosiaDiversion river


##### NEMO-4.2

* created new storage tree in `/results/forcing/LiveOcean/`:
  <!-- markdownlint-disable MD031 -->
  ```text
  LiveOcean/cas7_t1_x11ab/
  ├── boundary_conditions/
  └── downloaded/
  ```
  <!-- markdownlint-enable MD031 -->
  * uploaded `ubc0_2012.10.07_2012.12.31.nc` from `khawla`
    * note that file is not deflated
* created new `/results/forcing/3oceans12/` storage tree:
  <!-- markdownlint-disable MD031 -->
  ```text
  3oceans12/
  └── GEBCO2023Smag/
      ├── boundary_conditions/
      └── downloaded/
  ```
  <!-- markdownlint-enable MD031 -->
* created `/ocean/dlatorne/MEOPAR/aioOcean/` project to download the `3oceans12` files
  * 2483 files in ~3m49s


##### Dependency Updates

* Squash-merged dependabot PRs to update `pip` to 26.2 re: path traversal vulnerability
  * SalishSeaCast/docs
  * SalishSeaTools
  * MoaceanParcels
  * cookiecutter-MOD-pypkg
  * Reshapr
  * salishsea-site
  * FUN
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `soupsieve` to 2.8.4 re: regex DoS and memory exhaustion
  vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
  * erddap-datasets
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `mistune` to 3.3.0 re: CPU exhaustion DoS vulnerability
  * SalishSeaCast/docs
  * SalishSeaTools
  * MoaceanParcels
  * ECget
  * MOAD/docs
  * SOG-Bloomcast-Ensemble
  * erddap-datasets


##### Reshapr

* removed a redundant `osx-arm64` in the Pixi platform list that had started causing GHA workflow
  failures
* removed `exclude-newer` directives from Pixi config because scheduled monthly lockfile update
  workflows reduce to an acceptable level the "security patch churn" issue that I was worried about


##### Miscellaneous

* quieted Pixi warnings about caches on network/parallel filesystems on `ocean` machines with
  `pixi config set --global cache.repodata /tmp/pixi-cache-dlatorne/repodata`
  `pixi config set --global cache. /tmp/pixi-cache-dlatorne/conda-pypi-mapping`



#### Tue 14-Jul-2026

Worked at ESB

##### SalishSeaCast

* no obs for TheodosiaDiversion river
* no HRDPS 1km 12Z forecast


##### Miscellaneous

* researched `Asyncssh` package
* MOAD group mtg; see whiteboard


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR
  * Reshapr



#### Wed 15-Jul-2026

##### SalishSeaCast

* obs for TheodosiaDiversion river resumed at 08:10 on 14jul


##### ERDDAP

* investigated Peter Thompson's email re: ERDDAP timeouts
  * daily emails show many bad file messages for day-avg physics dataset that I tried to publish in
    March
  * realized that `fs.inotify` limits had reverted to low default values after last `skookum` reboot:
  * set new values:
    <!-- markdownlint-disable MD031 -->
    ```bash
      sudo sysctl fs.inotify.max_user_instances=2048
      sudo sysctl fs.inotify.max_user_watches=196608
      sudo sysctl -p
    ```
    <!-- markdownlint-enable MD031 -->
  * emailed Peter asking him to confirm if he is still having issues
  * removed day-avg physics dataset from config


##### SalishSeaNowcast

* continued changing to use Pixi for package & env mgmt; PR#477
  * added `fig-dev` feature and env based on `environment-fig-dev.yaml`
    * `pixi add --feature fig-dev jupyterlab`
    * `pixi workspace environment add fig-dev --solve-group dev --feature fig-dev`
    * `pixi upgrade --feature fig-dev jupyterlab`  # to get version pins
    * `pixi add --feature fig-dev pyramid pyramid_debugtoolbar pyramid_mako waitress`
    * had to manually add `dev` to `fig-dev = { features = ["fig-dev", "dev"], solve-group = "dev" }`
      to get `dev` dependencies installed in `fig-dev` env
    * updated fig-dev docs
  * added `sarracenia` feature and env based on `environment-fig-dev.yaml`
    * edited `environment-sarracenia.yaml`:
      * rename env to `sarracenia`
      * drop `nodefaults` channel
      * drop `pip` dependency
      * change to `python=3.14`
    * `pixi import -e sarracenia --format conda-env envs/environment-sarracenia.yaml`
    * `pixi upgrade -f sarracenia`  # to get version pins
    * added `[tool.pixi.feature.sarracenia.activation.env]` table to define envvars
      * confirmed with `pixi run -e sarracenia env | rg SARRA`


##### NEMO-4.2

* looked at code in `make_live_ocean_files` worker and `salishsea_tools/LiveOcean_BCs.py`
  * both are quite focussed on per-day low-passed files from LiveOcean



#### Thu 16-Jul-2026

##### Miscellaneous

* added `/etc/fstab` entry for `warehouse` drive on `khawla`
* replied to email from Louis Djate at Dalhousie re: accessing wave model nowcast files via the
  files interface on ERDDAP
* investigated Camryn's issue with slow starts of interactive sessions on `nibi`
  * possibly due to schedule config mess-up related to power management due to heatwave in Ontario


##### NEMO-4.2

* discussed `time` field correction of `gemlam` atmospheric forcing files with Susan:
  * she is going to have Dishika fix them
  * decided to let Dishika store the fixed files where she wants, then I will move bad files into a
    directory beside `/results/forcing/atmospheric/GEM2.5/gemlam/` and replace them with Dishika's files
* pinged Susan to check one the `3oceans12/` extraction files before we tall Li to remove them from hpfx
* suggested to Susan that we create a `#NEMO-4.2` channel
* emailed Kate@UW with our preference for day-per-file extractions from LiveOcean


##### SalishSeaNowcast

* continued changing to use Pixi for package & env mgmt; PR#477
  * deleted `environment-sarracenia.yaml`
  * deleted `requirements-sarracenia.yaml`
  * added `update-pixi-lockfile.yaml` workflow to run on the 1st of the month


##### `nibi`

* Susan reported missing forcing files on `nibi`:
  * uploaded missing files from `skookum` to `nibi` in `djl-xfer` `tmux` session:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /results/forcing/rivers/turbidity_est/
    time rsync -rLtv riverTurbEst201909_y2007*.nc \
      nibi:/project/rrg-allen/SalishSea/forcing/rivers/river_turb/
    time rsync -rLtv riverTurbEst201909_y2008*.nc \
      nibi:/project/rrg-allen/SalishSea/forcing/rivers/river_turb/
    cd /results/forcing/rivers/turbidity_201906//
    time rsync -rLtv riverTurbDaily201906_y2009*.nc \
      nibi:/project/rrg-allen/SalishSea/forcing/rivers/river_turb/
    cd /results/forcing/sshNeahBay/obs/
    time rsync -rLtv ssh_y2007*.nc nibi:/project/rrg-allen/SalishSea/forcing/sshNeahBay/obs/
    time rsync -rLtv ssh_y2008*.nc nibi:/project/rrg-allen/SalishSea/forcing/sshNeahBay/obs/
    time rsync -rLtv ssh_y2009*.nc nibi:/project/rrg-allen/SalishSea/forcing/sshNeahBay/obs/
    cd /results/forcing/NEP36/
    time rsync -rLtv NEP_v202209_y2007*.nc nibi:/project/rrg-allen/SalishSea/forcing/NEP36/
    time rsync -rLtv NEP_v202209_y2008*.nc nibi:/project/rrg-allen/SalishSea/forcing/NEP36/
    time rsync -rLtv NEP_v202209_y2009*.nc nibi:/project/rrg-allen/SalishSea/forcing/NEP36/
    ```
    <!-- markdownlint-enable MD031 -->



#### Fri 17-Jul-2026

##### SalishSeaCast

* `forecast2` runs failed
* `collect_weather 12 2.5km` was ~1h late


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR
  * gha-workflows
* Squash-merged dependabot PRs to update `jupyter-server` to 2.20.0 re: XSS vulnerability
  * erddap-datasets


##### `arbutus` Migration

* set up `openstackclient` installation on `khawla`
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /media/doug/warehouse/MEOPAR/
  git init openstack-client
  cd openstack-client
  git config --local user.email "dlatornell@eoas.ubc.ca"
  pixi init
  pixi add python=3.14 python-openstackclient
  ```
  <!-- markdownlint-enable MD031 -->
  * downloaded `ctb-onc-allen-openrc.sh` from dashboard "API Access" page
  * after a failed test, found
    https://docs.alliancecan.ca/wiki/Arbutus_Migration_Guide#Changing_the_RC_file_in_the_new_Arbutus_cloud
    and modified `ctb-onc-allen-openrc.sh` accordingly
    * `pixi add --pypi keystoneauth-websso`
  * successful test
  * checked `hostId` values for all of the VMs and found that they are all on different hypervisors
    * so much for my hypothesis about why `PMIX ERROR` arose when I added the 7th VM
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi shell
    source ctb-onc-allen-openrc.sh
    openstack server list
    openstack server show 430450ba-c770-4660-a30a-544fc613d585 | rg hostId
    ...
    ```
    <!-- markdownlint-enable MD031 -->
* tried to add 3 more IP addresses to UptimeRobot rules from 5-Jul monitoring event via CLI
  * rules exist, so I must have added them via the web interface
  * CLI is very verbose and a bit of a PITA to find the docs for
* discovered that persistent storage was not present on `nowcast0`
  * detached it via the web interface
  * reattached it via the web interface
    * interface says that it is attached to `/dev/vdc` but `lsblk -f` says that it is `/dev/vdd`
    * `sudo mount /dev/vdd /nemoShare` worked
    * got nothing when I remounted it on `nowcast1`
    * had to redo the bind mount and restart NFS
      <!-- markdownlint-disable MD031 -->
      ```bash
      sudo mount --bind /nemoShare/MEOPAR /export/MEOPAR
      sudo systemctl restart nfs-kernel-server.service
      ```
      <!-- markdownlint-enable MD031 -->
      then remount on compute nodes
* re-ran 10x20 8 node `nowcast-blue` test
  * got lots of segfaults before I did `export PMIX_MCA_gds=hash`
  * 9m44s; no rebuild
    * 45s slower than 3jul26 test; maybe due to VMs spread across hypervisors now
* installed `SalishSeaNowcast`
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /nemoShare/MEOPAR/nowcast-sys/
  git clone git@github.com:SalishSeaCast/SalishSeaNowcast.git
  git switch pixi
  pixi install
  ```
  <!-- markdownlint-enable MD031 -->
  * had to upload `nowcast-green/29jun26` restart files
  * had to set several `NOWCAST_*` envvars
  * got a somewhat successful run of `run_NEMO`
* re-ran 10x17 7 node `nowcast-blue` test
  * got `PMIX ERROR: PMIX_ERR_NOT_SUPPORTED` before I did `export PMIX_MCA_gds=hash`
    * that suggests that my hypothesis about the first 6 VMs having been on the same hypervisor may
      have been correct, but that changed when the VMs were restarted this week for hypervisor security
      updates
  * 10m1s; no rebuild
    * 37s slower than 3jul26; maybe due to VMs spread across hypervisors now



#### Sat 18-Jul-2026

##### SalishSeaCast

* `forecast2` runs failed
* `nowcast-blue` run failed
  * Susan found that the issue is NaN in river discharge for Roberts Creek
  * confirmed that `/results/forcing/rivers/observations/RobertsCreek_flow` has `nan` for 17jul26
  * persisted 16jul obs for Roberts Creek to 17jul
  * ran `make_runoff_file`
  * use `upload_forcing` to restart automation at ~14:20



#### Sun 19-Jul-2026

##### SalishSeaCast

* `forecast2` runs failed due to bad values in runoff file caused by `nan` in Roberts Creek obs csv
  file that `make_runoff_file` doesn't handle correctly
* deleted `nan` line from Roberts Creek obs csv file before `make_runoff_file` ran for `nowcast` runs
  * `make_201702_runoff_file` patched Roberts Creek


##### SalishSeaNowcast

* started updating `arbutus` deployment docs
  * decided to shelve what I did for a future PR because it is related to the `arbutus` migration,
    not Pixi


##### `arbutus` Migration

* hacked `arbutus:nowcast/workers/run_NEMO.py` to have the necessary `mpirun` command for 103 NEMO cores
* test run:
  <!-- markdownlint-disable MD031 -->
  ```bash
  pixi shell
  export PMIX_MCA_gds=hash
  export NOWCAST_ENV=/nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast/.pixi/envs/default
  export NOWCAST_LOGS=/nemoShare/MEOPAR/nowcast-sys/logs/nowcast
  export NOWCAST_YAML=/nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast/config/nowcast.yaml
  python -m nowcast.workers.run_NEMO $NOWCAST_YAML arbutus.cloud-nowcast nowcast --run-date 2026-06-30 --debug
  ```
  <!-- markdownlint-enable MD031 -->
  * 9m38s; no rebuild


### Week 30

#### Mon 20-Jul-2026

##### Miscellaneous

* quarterly ERDDAP showcase
  * FVON:
    * Cooper Van Vranken, Fishing Vessel Observation Network
    * sensors going along for the ride
  * FIShBOT:
    * Linus Stoltz
    * aggregated data product of in-situ bottom water temperature in NE Atlantic
    * buzzword: FAIR data (Findable Accessible Interoperable Reusable)
    * mint DOIs via Zenodo for their datasets for citations
  * PMEL use of GitHub for `datasets.xml` wrangling:
    * Ellen Koukel
    * private and very locked down in their GitHub org
      * maybe due to GHA workflow that builds `dataset.xml`?
    * very similar to my setup of `erddap-datasets` repo
      * not sure if my inspiration was PMEL or we both got inspired by some other project
        (probably OceanHackWeek 2019 IOOS `colocate` project - now dormant)
    * Chris says: "As of version 2.25 we also support using XInclude (with the SAXParser)."
    * github.com/NOAA-PMEL/erddap-refresh/
  * DuckDB and ERDDAP:
    * Roy Mendelssohn
    * Posit Assistant
    * collection of agentic skills
    * a bunch of other stuff; links in summary from Chris in gmail


##### SalishSeaCast

* `forecast2` runs failed due to bad values in runoff file caused by `nan` in Roberts Creek obs csv
  file that `make_runoff_file` doesn't handle correctly
* deleted `nan` line from Roberts Creek obs csv file after `make_runoff_file` ran for `nowcast` runs
* restarted automation:
  <!-- markdownlint-disable MD031 -->
  ```bash
  make_runoff_file v202108
  upload_forcing arbutus nowcast+
  upload_forcing robot.nibi nowcast+
  upload_forcing optimum nowcast+
  upload_forcing orcinus nowcast+
  ```
  <!-- markdownlint-enable MD031 -->


##### `arbutus` Migration

* changed config item to `salishsea_cmd: pixi run -m /nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast salishsea`
* test run:
  <!-- markdownlint-disable MD031 -->
  ```bash
  export PMIX_MCA_gds=hash
  export NOWCAST_ENV=/nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast/.pixi/envs/default
  export NOWCAST_LOGS=/nemoShare/MEOPAR/nowcast-sys/logs/nowcast
  export NOWCAST_YAML=/nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast/config/nowcast.yaml
  pixi shell -m /nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast
  python -m nowcast.workers.run_NEMO $NOWCAST_YAML arbutus.cloud-nowcast nowcast --run-date 2026-06-30 --debug
  ```
  <!-- markdownlint-enable MD031 -->
  * 10m23s; includes `combine` and `gather`
  * 11x18 run:
    * 9m50s
* built `SalishSeaCast` NEMO configuration
* rsync-ed `nowcast-green.v202111/29jun26/namelist_cfg` from `skookum`
  * test runs:
    * 11x18: 22m36s compared to 1h46s for today's run on old-arbutus
    * 10x20: 22m14s


##### NEMO-4.2

* suggested that Susan try:
  <!-- markdownlint-disable MD031 -->
  <!-- markdownlint-disable MD013 -->
  ```fortran
  !-----------------------------------------------------------------------
  &namsbc_core   !   namsbc_core  CORE bulk formulae
  !-----------------------------------------------------------------------
  !         !  file name         ! frequency (hours) ! variable  ! time interp. !  clim   ! 'yearly'/ ! weights   ! rotation !
  !         !                    !  (if <0  months)  !   name    !   (logical)  !  (T/F ) ! 'monthly' ! filename  ! pairing  !
    sn_wndi = 'NEMO-atmos/hrdps',        1,           'u_wind',    .false.,      .false.,  'daily',    '',         'Uwnd'
  ...
  ```
  <!-- markdownlint-enable MD031 -->
  <!-- markdownlint-enable MD013 -->
  to get the downscaled atmospheric forcing to work without a weights file
  * brain-fart!



#### Tue 21-Jul-2026

Worked at ESB

##### SalishSeaCast

* `forecast2` runs failed due to bad values in runoff file caused by `nan` in Roberts Creek obs csv
  file that `make_runoff_file` doesn't handle correctly
* deleted `nan` line from Roberts Creek obs csv file before `make_runoff_file` ran for `nowcast` runs


##### SalishSeaNowcast

* continued changing to use Pixi for package & env mgmt; PR#477
  * added `.env-arbutus` envvars template file
  * updated deployment docs for `arbutus`


##### Miscellaneous

* MOAD group mtg; see whiteboard
* analyzed quotes for new servers and discussed them briefly with Susan and Henryk
* helped Darren sort out Jupyter kernel issue on `chum` and oriented him to `Reshapr`


#### Wed 22-Jul-2026

##### SalishSeaCast

* `forecast2` runs failed due to bad values in runoff file caused by `nan` in Roberts Creek obs csv
  file that `make_runoff_file` doesn't handle correctly
* deleted `nan` line from Roberts Creek obs csv file before `make_runoff_file` ran for `nowcast` runs
* `upload_forcing orcinus` failed due to connection timed out, then bad host key
* `make_turbidity_file` failed due to insufficient data


##### Miscellaneous

* restored YubiKey set up as alternative unlock mechanism on `khawla` for auth with 1password ssh agent
  * refs:
    * Thu 20-Nov-2025 notes on setup for `kudu`
    * Sat 15-Nov-2025 notes on setup for `khawla`
    * ref https://support.system76.com/articles/yubikey-login/
      <!-- markdownlint-disable MD031 -->
    ```bash
    # open spare root terminal in case I need to revert things
    sudo su
    # in regular terminal
    sudo apt install -y libpam-yubico yubikey-personalization yubikey-manager
    # store previously generated challenge file from YubiKey slot 2
    sudo mkdir /var/yubico
    sudo chown root /var/yubico
    sudo chmod 700 /var/yubico
    ykpamcfg -2 -v
    sudo mv ~/.yubico/challenge-<SERIAL> /var/yubico/$USER-<SERIAL>
    sudo chown root:root /var/yubico/$USER-<SERIAL>
    sudo chmod 600 /var/yubico/$USER-<SERIAL>
    # enable YubiKey authentication
    sudo dpkg-reconfigure libpam-yubico
    # in the 1st panel, set parameters (debugging enabled) for Yubico PAM to:
    mode=challenge-response debug chalresp_path=/var/yubico
    # in the 2nd panel, add Yubico authentication with YubiKey to the list of enabled profiles
    # that dpkg-reconfigure results in a line added to /etc/pam.d/common-auth
      auth required pam_yubico.so mode=challenge-response chalresp_path=/var/yubico
    # delete that line
    # copy polkit-1 config
    sudo cp /usr/lib/pam.d/polkit-1 /etc/pam.d/polkit-1
    # add PAM config to enable YubiKey as sufficient authentication
    sudo nano /etc/pam.d/yubico-sufficient
    auth sufficient pam_yubico.so mode=challenge-response chalresp_path=/var/yubico
    # set YubiKey as sufficient auth for polkit-1
    sudo nano /etc/pam.d/polkit-1
    @include yubico-sufficient  # above @include common-auth
    ```
    <!-- markdownlint-enable MD031 -->
* more analysis of quotes for MOAD server upgrades
  * found C$ price for 960G OS SSDs
    * smallest available in data centre category
  * found C$ price for 7.68T SSDs
  * found C$ price for AMD EPYC 9335 32-core CPU
  * found US$ price for Micron MTC20F1045S1RC64BD2 32GB DDR5-6400 ECC RDIMM 1Rx4 RAM module
  * discussion with Susan concluded that RAM is almost 50% of the cost of the compute server
  * idea to go forward:
    * buy storage server as quoted
      * maybe only need 11 HDDs due to shared hot spare
      * maybe upgrade to 30G HDDs
    * buy half of the quoted compute server
      * 1 x AMD EPYC 9335 32-core CPU
      * 256 G RAM
      * 2 x 960G SSDs for OS
      * drop 2 x 7.68T SSDs for cache/scratch
    * remove all storage "duties" from `skookum` and `salish`
    * retire `salish`
    * keep `skookum` as web/app server because we need its 128G RAM for those workloads
  * zoom w/ Henryk
    * reduce OS SSDs to 480G
    * reduce storage server HDDs to 24G
    * compute server chassis is 2 blade - make correct
      * reduce to 2 x 24 CPUs
        * I found price - probably only saves ~C$4k
      * reduce RAM to 384G
        * probably saves ~US$7k
      * reduce OS SSDs to 2 x 480G from 4 x 960G


##### Dependency Updates

* Squash-merged dependabot PRs to update `pillow` to 12.3.0 re: multiple vulnerabilities
  * SOG-Bloomcast-Ensemble
  * MoaceanParcels
  * SalishSeaTools
  * MOAD/docs
  * Reshapr
  * moad_tools
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `setuptools` to 83.0.0 re: MANIFEST.in exclusion bypass vulnerability
  * MOAD/docs
  * moad_tools
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * MoaceanParcels
  * Reshapr


##### NEMO-4.2

* created weights file for Dishika's downscaled atmospheric forcing files for Susan's testing:
  * refs:
    * 10jul26 work journal notes
    * https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/nemo-forcing/atmospheric.html#creating-new-weights-files
  * created symlinks in `/data/dlatorne/MEOPAR/grid/` required to run `get_weight_nemo`:
    <!-- markdownlint-disable MD031 MD013 -->
    ```bash
    cd /data/dlatorne/MEOPAR/grid/
    ln -sf /ocean/dtaneja/MOAD/analysis-dishika/notebooks/results/daily_downscaled_2008_final/downscaled_y2008m01d01.nc atmos.nc
    ln -sf bathymetry_202108.nc bathy_meter.nc
    ```
    <!-- markdownlint-enable MD031 MD013 -->
  * copied namelist and symlinked it to the file name that `get_weight_nemo` expects:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cp ../namelist.get_weight_nemo.hrdps namelist.get_weight_nemo.NEMO-NEMO
    ln -s namelist.get_weight_nemo.NEMO-NEMO namelist
    ```
    <!-- markdownlint-enable MD031 -->
  * generated weights file with:
    `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    * that creates `met_gem_weight.nc`
  * cleaned up weights file with `tools/I_ForcingFiles/Atmos/ImproveWeightsFile.ipynb`
    * stored resulting file as `/data/dlatorne/MEOPAR/grid/weights-NEMO_202108.nc`



#### Thu 23-Jul-2026

##### SalishSeaCast

* `forecast2` runs failed due to bad values in runoff file caused by `nan` in Roberts Creek obs csv
  file that `make_runoff_file` doesn't handle correctly
* deleted `nan` line from Roberts Creek obs csv file before `make_runoff_file` ran for `nowcast` runs
* `upload_forcing orcinus` failed due to connection timed out, then bad host key
* tested deployment `pixi` branch of `SalishSeaNowcast` on `skookum`
  * shutdown at ~15:15:
      <!-- markdownlint-disable MD031 -->
      ```bash
      pkill -f collect_weather 00
      pkill -f crop_gribs 00
      supervisorctl shutdown
      ```
      <!-- markdownlint-enable MD031 -->
  * deployed `pixi` branch on `skookum`:
      <!-- markdownlint-disable MD031 -->
      ```bash
      cd /SalishSeaCast/SalishSeaNowcast
      git pull
      git switch pixi
      pixi install
      pixi install -e sarracenia
      cp .env-skookum .env
      # edit API tokens and URLs into .env from ../nowcast-env-activate-envvars.sh
      ```
      <!-- markdownlint-enable MD031 -->
  * start automation at ~15:30:
      <!-- markdownlint-disable MD031 -->
      ```bash
      cd /SalishSeaCast/SalishSeaNowcast
      pixi shell
      source .env
      supervisord -c $NOWCAST_CONFIG/supervisor.ini
      supervisorctl -c $NOWCAST_CONFIG/supervisor.ini status
      # message-broker, log_aggregator and manager are working
      # sarracenia clients failed
      collect_weather 00 2.5km
      crop_gribs 00 2026-07-24
      ```
      <!-- markdownlint-enable MD031 -->
  * reverted `sarracenia` environment to versions of Python and `metpx-sarracenia` in `sarracenia-env`:
      <!-- markdownlint-disable MD031 -->
      ```bash
      pixi add -f sarracenia python=3.11.0
      pixi add -f sarracenia --pypi metpx-sarracenia==2.22.10.post2
      pixi install -e sarracenia
      # switch to default env sub-shell
      supervisorctl -c $NOWCAST_CONFIG/supervisor.ini start sr_subscribe-hydrometric
      supervisorctl -c $NOWCAST_CONFIG/supervisor.ini start sr_subscribe-hrdps-continental
      ```
      <!-- markdownlint-enable MD031 -->
  * can't deploy `pixi` branch on `arbutus` because`glibc` is too old
    * reverted `arbutus` config changes on `skookum` for envvars, python interpreter, and `salishsea` command
      so that we might be able to run with pre-Pixi `SalishSeaNowcast` on old-arbutus
  * HRDPS 00Z files were downloaded by `sarracenia` but not collected or cropped
    * suspect that collect & crop workers died when I disconnected from `skookum` because I started
      and backgrounded them in a Pixi sub-shell
    * started 06Z collect & crop workers via `pixi run ...`


##### SalishSeaNowcast

* investigated `make_runoff_file` handling of `nan` obs for rivers other than Theodosia:
  * patching gets skipped because the date is valid
  * maybe we want `collect_river_data` to skip the date completely instead of writing a `nan`
  * discuss with Susan tomorrow
* continued changing to use Pixi for package & env mgmt; PR#477
  * updated `.env` file path, Python interpreter path & `salishsea` command in config for `arbutus`
  * added `.env-skookum` template file for envvars
  * updated deployment docs for `skookum`
  * tested deployment on `skookum`
    * had to revert Python and `metpx-sarracenia` versions in `sarracenia` env
    * can't deploy on old-arbutus because `glibc` is too old


##### Miscellaneous

* monitored `khawla` resources:
  * ~30% memory (~20G) while working on SalishSeaNowcast code



#### Fri 24-Jul-2026

##### SalishSeaCast

* got `nan` in Roberts Creek obs csv file
* continued testing deployment of `pixi` branch of `SalishSeaNowcast` on `skookum`:
  * `collect_weather 06 2.5km` succeeded
  * `crop_gribs 06` timed out with 528 files unprocessed
  * `collect_weather 12 2.5km` succeeded
  * `crop_gribs` isn't working correctly; maybe `watchdog`
    * discovered that failure is due to
      "AttributeError: module 'xarray.backends.api' has no attribute '_validate_dataset_names'"
      from `xarray_to_grib.to_grib()`
      * new env versions:
        * `xarray` 2026.4.0
        * `cfgrib` 0.9.15.1
      * old env versions:
        * `xarray` 2025.9.0
        * `cfgrib` 0.9.15.1
      * traced to refactoring of `xarray.backends` in sep2025 (released in 2025.9.1) and
        corresponding fix in `cfgrib.xarray_to_grib` in oct2025 (not yet released)
        * need to decide to pin `xarray` or switch to `cfgrib` from GitHub
          * pin `xarray` at 2025.9.0 because my trust in the `cfgrib` dev processes is very low
  * recovery:
    <!-- markdownlint-disable MD031 -->
    ```bash
    collect_weather 00 2.5km --backfill 2026-07-24 --debug
    crop_gribs 00 --backfill --debug
    crop_gribs 06 --backfill --debug
    crop_gribs 12 --backfill --debug
    # delete nan line from /results/forcing/rivers/observations/RobertsCreek_flow
    make_runoff_file v202108
    grib_to_netcdf nowcast+
      # lots of warnings re: issue#390
    upload_forcing optimum-hindcast nowcast+
      # lots of "paramiko.ssh_exception.IncompatiblePeer: Incompatible ssh peer (no acceptable host key)"
    upload_forcing robot.nibi nowcast+
    upload_forcing arbutus.cloud-nowcast nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
  * `upload_forcing` failed with "paramiko.ssh_exception.IncompatiblePeer: Incompatible ssh peer (no acceptable host key)"
    * lots of breaking changes in `paramiko=5.0.0` released on 9may26
    * reverted to `paramiko=4.0.0`
  * recovery continued:
    <!-- markdownlint-disable MD031 -->
    ```bash
    upload_forcing optimum-hindcast nowcast+
    # orcinus has host key change
    upload_forcing robot.nibi nowcast+
    upload_forcing arbutus.cloud-nowcast nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
  * `run_NEMO nowcast` failed to launch:
    * `manager-stderr` revealed that the problem was the envvars and Python paths because I didn't
      restart the manager after I changed them on `skookum` because we can't use the Pixi deployment
      on the old `arbutus`
  * recovery continued:
    <!-- markdownlint-disable MD031 -->
    ```bash
    supervisorctl restart manager
    upload_forcing arbutus.cloud-nowcast nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
    * time steps at ~12:40
  * runs completed at ~14:35
  * `make_averaged_dataset` failed because I forgot to change `dask` cluster on `salish` to the new env
    * restarted cluster scheduler and workers on `salish` using `pixi run ...`
    * re-ran 3 `make_averaged_dataset` workers on `skookum`


##### NEMO-4.2

* got Globus link from Kate@UW for sharing 2013-2024 day-per-file collection of new LiveOcean version
  (`cas7_t1_x11[a]b`) low-pass filtered boundary extraction files


##### SalishSeaNowcast

* continued changing to use Pixi for package & env mgmt; PR#477
  * pinned `python=3.11.0` and `metpx-sarracenia=2.22.10.post2` in `sarracenia` env. Those are the
    versions that we are using in the `mamba` production environment. Later version produce errors,
    but debugging is unwarranted because migration to `metpx-sr3` is on the roadmap soon.
  * pinned `xarray=2025.9.0` because `cfgrib` has not yet done a release to accommodate the refactoring
    of `xarray.backends` in `xarray=2025.9.1`. `cfgrib` uses a private function that was moved in the
    refactoring.
  * added Pixi badges to README and dev docs
  * updated release process docs to use Pixi commands
* worked on `make_runoff_file` handling of `nan` obs for rivers other than Theodosia:
  * discuss with Susan and agreed that we want `collect_river_data` to skip the date completely
    instead of writing a `nan`
    * implemented on `skookum` for testing tomorrow


##### Dependency Updates

* Squash-merged dependabot PRs to update `jupyterlab` to 4.5.10 re: multiple vulnerabilities
  * SOG-Bloomcast-Ensemble
  * SalishSeaTools
  * MoaceanParcels
* Squash-merged dependabot PRs to update `setuptools` to 83.0.0 re: MANIFEST.in exclusion bypass vulnerability
  * cookiecutter-MOAD-pypkg
  * salishsea-site
  * SOG-Bloomcast
  * AtlantisCmd
  * SalishSeaCmd
  * NEMO-Cmd
  * FUN
  * SalishSeaCast/docs
  * gha-workflows
  * NEMO_Nowcast
* Squash-merged dependabot PRs to update `gitpython` to 3.1.54 re: multiple vulnerabilities
  * AtlantisCmd
  * SalishSeaCmd
  * NEMO-Cmd



#### Sat 25-Jul-2026

##### SalishSeaCast

* no obs for Roberts Creek
* `make_plots nemo forecast? publish` failed with "ValueError: 'PDT' not recognized as a timezone."
  from `arrow`
* updated `SalishSeaNowcast` deployment on `skookum` to v26.1
* moved repo clones that are now included in `SalishSeaNowcast` to `/SalishSeaCast/unneeded-clones/`
* updated `SalishSeaNowcast` deployment on `new-arbutus` to v26.1


##### SalishSeaNowcast

* finished changing to use Pixi for package & env mgmt; PR#477
  * deleted `environment-prod.yaml`
* dependency updates from `dependabot`:
  * `pillow`
  * `gitpython`
  * `setuptools`
* released v26.1



#### Sun 26-Jul-2026

##### SalishSeaCast

* no obs for Roberts Creek
* `make_plots nemo forecast? publish` failed with "ValueError: 'PDT' not recognized as a timezone."
  from `arrow`
* commented out `orcinus-nowcast-agrif` section of `nowcast-yaml` on `skookum` to stop forcing uploads
  to `orcinus` that are failing due to changed host key
  * preparatory to remove all operations concerning `orcinus`
* added `new-arbutus.cloud` and `new-arbutus.cloud-nowcast` hosts to `skookum` ssh config
* backfilled forcing uploads to `new-arbutus` from 1jul26 to today via bash loops
* `make_plots nemo nowcast-green research` failed because I moved `tools/` clone aside but the worker
  need `tools/bathymetry/thalweg_working.txt`
  * moved the clone back and re-ran the worker manually


##### SalishSeaNowcast

* pushed fix for missing river discharge obs values; PR#486
* added readthedocs automation rule to only build when documentation files change
* added Pixi task to run an arbitrary worker; PR#487
  * that allows: `pixi run worker upload_forcing -- new-arbutus.cloud-nowcast turbidity --debug`
* started debugging `ValueError` failure in `make_plots nemo forecast? publish`; PR#488
  * the problem is that `local_datetime.tzinfo.tzname(local_datetime.datetime)` evaluates to "PDT"
    but when we try to use that in `arrow.replace(tzinfo=)` it isn't accepted; the replace function
    wants something like "Canada/Pacific"
    * this seems to matter in at least 2 places in `compare_tide_prediction_max_ssh` but maybe nowhere else
    * hacked `figures.shared.localize_time()` to explicitly set `data_array.attrs["tz_name"] = "Canada/Pacific"`
  * this is probably a result of moving from `arrow=1.3.0` to `arrow=1.4.0` because the latter migrated
    "to use ZoneInfo for timezones instead of pytz"
  * resolved by adding "utc_offset" attribute to dataset with value from `.strftime(":z")` that is
    ISO8601 UTC offset (like "-07:00"); that values is accepted by `arrow.replace()` and `arrow.to()`


##### Miscellaneous

* added `new-arbutus.cloud-nowcast` host to `khawla` ssh config


### Week 31

#### Mon 27-Jul-2026

##### SalishSeaCast

* no obs for Roberts Creek
* `crop_gribs 06` reported 216 unprocessed files at 04:51 but it didn't stop
  * log files were massive (26G)
  * rotated logs
  * `crop_gribs 06` was spewing errors very fast
  * killed `crop_gribs 06`
  * rotated logs again
  * 06Z forecast is only used for `forecast2` runs
* `nowcast-blue` and onward automation appears to be working
  * several "WARNING [make_plots] findfont: Failed to find font weight medium, now using 400."
* pull `make_plots nemo forecast? publish` fix; PR#488
* restart manager to load config changes re: forcing uploads to `orcinus` and `new-arbutus`
* backfill `crop_gribs 06`
  * `pixi run worker crop_gribs -- 06 --backfill --debug`
    * failed with "EOFError: No valid message found:
        '/results/forcing/atmospheric/continental2.5/GRIB/20260727/06/026/20260727T06Z_MSC_HRDPS_VGRD_AGL-10m_RLatLon0.0225_PT026H.grib2'"
      * short file
      * downloaded new copy from `hpfx`
  * successfully re-ran `pixi run worker crop_gribs -- 06 --backfill --debug`


##### SalishSeaNowcast

* pushed fix for `ValueError` failure in `make_plots nemo forecast? publish`; PR#488
* added `pandas-stubs` and `scipy-stubs` to `dev` and `fig-dev` environments to keep Pycharm happy; PR#489


##### NEMO-4.2

* created weights file for Dishika's downscaled atmospheric forcing files for Susan's testing:
  * this version is from a file that Dishika created that has 0-360 lons
  * refs:
    * 22jul26 work journal notes
    * https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/nemo-forcing/atmospheric.html#creating-new-weights-files
  * created symlinks in `/data/dlatorne/MEOPAR/grid/` required to run `get_weight_nemo`:
    <!-- markdownlint-disable MD031 MD013 -->
    ```bash
    cd /data/dlatorne/MEOPAR/grid/
    ln -sf /ocean/dtaneja/MOAD/analysis-dishika/notebooks/results/daily_downscaled_2008_lon360_sample/downscaled_y2008m01d01_lon360.nc atmos.nc
    ln -sf bathymetry_202108.nc bathy_meter.nc
    ```
    <!-- markdownlint-enable MD031 MD013 -->
  * copied namelist and symlinked it to the file name that `get_weight_nemo` expects:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cp ../namelist.get_weight_nemo.hrdps namelist.get_weight_nemo.NEMO-NEMO
    ln -s namelist.get_weight_nemo.NEMO-NEMO namelist
    ```
    <!-- markdownlint-enable MD031 -->
  * generated weights file with:
    `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    * that creates `met_gem_weight.nc`
  * cleaned up weights file with `tools/I_ForcingFiles/Atmos/ImproveWeightsFile.ipynb`
    * stored resulting file as `/data/dlatorne/MEOPAR/grid/weights-NEMO_202108.nc`
  * another go-round with `/home/sallen/MEOPAR/ANALYSIS/analysis-susan/notebooks/Downscaling/down_test_y2008m01d01.nc`


##### `arbutus` Migration

* started work on getting wwatch3 to run:
  * added code to head node `$HOME/.bash_aliases` to add wwatch3 `bin/` and `exe/` paths to `PATH` if they exist,
    and export environment variables to enable wwatch3 to use netCDF4
    * different from docs; suspect because VSCode doesn't always? load `~/.profile`
  * copied `wwatch3.v5.16.tar.gz` tarball from old-arbutus
  * unpacked and installed wwatch3
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir /nemoShare/MEOPAR/nowcast-sys/wwatch3-5.16
    cd /nemoShare/MEOPAR/nowcast-sys/wwatch3-5.16
    tar -xvzf /nemoShare/MEOPAR/nowcast-sys/wwatch3.v5.16.tar.gz
    ./install_ww3_tar
    ```
    <!-- markdownlint-enable MD031 -->
  * followed docs to build wwatch3
    * had to use terminal to clone `SalishSeaWaves` because ssh agent wasn't working in VSCode
    * failure building `w3iorsmd`:
      * https://fortran-lang.discourse.group/t/array-element-actual-argument-assumed-size-dummy/9649/14
        suggests that this might be worked around with `gfortran -fcheck=array-temps`
        * hacked that into `comp`, but it didn't help


##### Miscellaneous

* continued work on creating weights file for HRDPS-1km and HRDPS-subsampled atmospheric forcing files for Junqi:
  * refs:
    * 10jul26 work journal notes
    * https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/nemo-forcing/atmospheric.html#creating-new-weights-files
  * created symlinks in `grid/` required to run `get_weight_nemo`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /data/dlatorne/MEOPAR/grid/
    ln -sf /ocean/jqiu/HRDPS_1km/hrdps_1km_y2023m03d01.nc atmos.nc
    ln -sf bathymetry_202108.nc bathy_meter.nc
    ```
    <!-- markdownlint-enable MD031 -->
  * copied namelist and symlinked it to the file name that `get_weight_nemo` expects:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cp namelist.get_weight_nemo.hrdps namelist.get_weight_nemo.hrdps-1km
    ln -sf namelist.get_weight_nemo.hrdps-1km namelist
    ```
    <!-- markdownlint-enable MD031 -->
  * generated weights file with:
    `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    * that creates `met_gem_weight.nc`
  * cleaned up weights file with `tools/I_ForcingFiles/Atmos/ImproveWeightsFile.ipynb`
    * stored resulting file as `/data/dlatorne/MEOPAR/grid/weights-HRDPS-1km_202108.nc` and pushed it
  * created symlinks in `grid/` required to run `get_weight_nemo`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /data/dlatorne/MEOPAR/grid/
    ln -sf /ocean/jqiu/HRDPS_subsampled/hrdps_subsampled_y2023m03d01.nc atmos.nc
    ln -sf bathymetry_202108.nc bathy_meter.nc
    ```
    <!-- markdownlint-enable MD031 -->
  * copied namelist and symlinked it to the file name that `get_weight_nemo` expects:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cp namelist.get_weight_nemo.hrdps namelist.get_weight_nemo.hrdps-subsampled
    ln -sf namelist.get_weight_nemo.hrdps-subsampled namelist
    ```
    <!-- markdownlint-enable MD031 -->
  * generated weights file with:
    `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    * that creates `met_gem_weight.nc`
  * cleaned up weights file with `tools/I_ForcingFiles/Atmos/ImproveWeightsFile.ipynb`
    * stored resulting file as `/data/dlatorne/MEOPAR/grid/weights-HRDPS-subsampled_202108.nc` and pushed it



#### Tue 28-Jul-2026

Worked at ESB

##### SalishSeaCast

* no obs for Roberts Creek
* `crop_gribs 12` stalled with 2 unprocessed files
* `forecast/28jul26` failed
  * failure cascaded to wwatch3 runs
  * zonal velocity is larger than 20 m/s, max abs(U):   20.49    , i j k:     2  392    4


##### Miscellaneous

* MOAD group mtg; see whiteboard
* started looking at installing Globus on `skookum` or `salish`:
  * https://docs.globus.org/cli/
  * `globus-cli` and `globus-sdk` are available on `conda-forge`
  * `pixi global install globus-cli`
  * `globus login` took me through the auth flow using my Alliance identity
  * collection uuid is in the URL that Kate sent or on the collection information page in the web UI
    that it points to
  * `globus ls uuid` gave me a list of the year-extraction directories in the collection
  * it looks like I need to have a Globus Connect Personal or Globus Connect Server instance running
    on `skookum` or `salish` in order to be able to do transfers



#### Wed 29-Jul-2026

##### SalishSeaCast

* Roberts Creek obs resumed
* Fraser River turbidity obs stopped after 03:10 28jul
* `forecast2/29jul26` failed due to no restart file from `forecast/28jul26`
  * no `wwatch3-forecast2` run
* `nowcast-blue/29jul26` failed
  * zonal velocity is larger than 20 m/s, max abs(U):   20.38    , i j k:     2  392    4
* recovery started at ~09:15:
  * deleted `arbutus:nowcast-blue/29jul26/`
  * Susan smoothed the `nowcast-green/28jul26` physics restart file
  * uploaded the `nowcast-green/28jul26` physics restart file to `arbutus`
  * `pixi run worker make_forcing_links -- arbutus.cloud-nowcast nowcast+`


##### SalishSeaNowcast

* noting that VSCode automatically runs `pixi shell` in new terminal session when I remote to `skookum`,
  I experimented with automating envvar loading:
  * added:
    <!-- markdownlint-disable MD031 -->
    ```toml
    [tool.pixi.activation]
    scripts = [".env"]
    ```
    <!-- markdownlint-enable MD031 -->
    * maybe only works for new remote server launches???


##### Miscellaneous

* Sharcnet webinar:
  * "From Hallucination to Grounded Answers: An Introduction to Retrieval-Augmented Generation (RAG)"
  * Nast Shahparian, York
  * for 2 or 3 PDFs, just upload them to model
  * RAG earns its keep at scale
  * RAG provides privacy, control, reusability
  * pipeline: chunk, embed, vector storage
  * demo with LangChain RAG framework
    * run on Sharcnet hosted model - no GPU needed
      * AI-inference-as a-Service (AIaaS) pilot; request access
        * OpenAI-compatible API
  * when RAG gives a bad answer, debug the retrieval, not the model
  * RAG can still lie or hallucinate; need to explicitly tell models not to guess
  * LlamaIndex is an alternative framework
* answered email from Louis@Dal re: wwatch3 grid and GIS projections; need to interpolate


##### `trillium`

* figured out that Susan's failures of `salishsea combine` is due to `trillium` not allowing writes
  to `$HOME` from compute nodes
  * resolution is to use `pixi run --as-is ...` in `SalishSeaNEMO.sh` so that Pixi modifies neither
    the lockfile nor the environment
* uninstalled `NEMO-Cmd` and deleted its clone
* uninstalled `SalishSeaCmd` from `~/.local/bin/` via `pip`
* updated `SalishSeaCmd` and installed it via Pixi
* uninstalled `mamba` and `conda`
* got Susan to test quieting Pixi warnings from `SalishSeaNEMO.sh` by adding:
  `export PIXI_CACHE_DIR=$SLURM_TMPDIR/pixi-cache-$USER`
  * successful


##### SalishSeaCmd

* changed to `pixi run --as-is ...` in `SalishSeaNEMO.sh` re: findings above from `trillium`; PR#159
  * got Susan to test the branch for me on `trillium`



#### Thu 30-Jul-2026

Treadmill stress test at VGH Cardiology

##### SalishSeaCast

* `forecast2` runs were successful
* Fraser River turbidity obs stopped after 03:10 28jul


##### `arbutus` Migration

* continued work on getting wwatch3 to run:
  * followed docs to build wwatch3:
    * continued working on failure building `w3iorsmd`:
      * reverted `gfortran -fcheck=array-temps` hack in `comp` from 27jul
      * found https://github.com/NOAA-EMC/WW3
        * it's >>v5.16
        * found https://github.com/NOAA-EMC/WW3/pull/713
          * hacked `-fallow-argument-mismatch` into `comp` and got through many more module compiles
    * build failed while linking `ww3_prnc` due to many `undefined reference to __netcdf_MOD_nf90_*`
      * need to use `nf-config` instead of `nc-config` to get libs string
    * success!



#### Fri 31-Jul-2026

##### SalishSeaCast

* no Fraser River turbidity obs


##### SalishSeaCmd

* finished changing to `pixi run --as-is ...` in `SalishSeaNEMO.sh` re: findings above from `trillium`; PR#159
  * Susan successfully tested the branch for me on `trillium`
* Susan also confirmed that `pixi config set --global cache.repodata /tmp/pixi-cache-$USER/repodata`
  quiets the Pixi warnings from both `pixi run salishsea run ...` on login nodes, and from
  `pixi run salishsea ...` commands in `SalishSeaNEMO.sh` in SLURM jobs on compute nodes


##### `arbutus` Migration

* continued work on getting wwatch3 to run:
  * followed docs to set up run dirs:
    * successfully ran `ww3_grid | tee ww3_grid.out`
  * created **provisional** `mpi_hosts.wwatch3` file that uses `nowcast[1-5]` nodes
    * needs to be replaced for `wwatch3` running concurrently with `nowcast-green`
  * test run:
    <!-- markdownlint-disable MD031 -->
    ```bash
    source /nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast/.env
    pixi run worker make_ww3_wind_file -- arbutus.cloud-nowcast forecast --run-date 2026-06-30 --debug
    pixi run worker make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-06-30 --debug
      # failed - need to run NEMO forecast first
    pixi run worker run_NEMO -- arbutus.cloud-nowcast forecast --run-date 2026-06-30 --debug
      # 10x17 on 7 nodes: 14m47s
    pixi run worker make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-06-30 --debug
    pixi run worker run_ww3 -- arbutus.cloud-nowcast nowcast --run-date 2026-06-30 --debug
    ```
    <!-- markdownlint-enable MD031 -->
    * success: 5m46s
    * realized later that I had not uploaded the restart file, so it was from quiescent initial wave state
* set up to compare results between new and old arbutus runs in `analysis-doug`
  * `nowcast-blue` salinity has max absolute difference of 3.8e-6 g/kg


##### Miscellaneous

* huddle with Becca re: using Reshapr to process her `fir` run results
  * can Reshapr do spatial aggregation?
  * need to run `salishsea split-results` to make things clean



## August

<!-- markdownlint-disable MD001 -->
#### Sat 1-Aug-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* no Fraser River turbidity obs


##### Miscellaneous

* helped Becca s out why she couldn't clone Reshapr on `fir`



#### Sun 2-Aug-2026

##### SalishSeaCast

* no Fraser River turbidity obs


##### `arbutus` Migration

* continued work on getting wwatch3 to run:
  * set up 5 compute node instances:
    * Details:
      * name: `wwatch[1-5]`
      * description: `SalishSeaCast system compute node`
      * availability zone: Any
      * count: 1
    * Source:
      * boot source: image
      * create new volume: no
      * image: `Ubuntu-24.04-x64-2025-08`
    * Flavour: `cb16-60gb-560`
    * Network: `ctb-onc-allen-network`
    * Network Ports: none
    * Security Groups: `default`
    * Key Pair: `arbutus-cloud-ed25519-29sep23`
  * added IP addresses to `~/.ssh/config`
  * added nodes to `~/mpi_hosts.wwatch3`
  * mounted `/nemoShare/MEOPAR/` on nodes
  * uploaded wwatch-nowcast/29jun26/
  * test run with restart:
    <!-- markdownlint-disable MD031 -->
    ```bash
    source /nemoShare/MEOPAR/nowcast-sys/SalishSeaNowcast/.env
    pixi run worker run_ww3 -- arbutus.cloud-nowcast nowcast --run-date 2026-06-30 --debug
    ```
    <!-- markdownlint-enable MD031 -->
    * success: 5m34s
* continued to compare results between new and old arbutus runs in `analysis-doug`
  * `nowcast-green` salinity & diatoms
  * `forecast` salinity
  * `wwatch3-nowcast` significant wave height
* changed automation to run on new `arbutus.cloud`:
  * rsync-ed today's run results from `skookum` to new `arbutus.cloud`:
    * `forecast2`
    * `forecast`
    * `nowcast`
    * `nowcast-green`
    * `wwatch3-forecast`
    * `wwatch3-forecast2`
    * `wwatch3-nowcast`
  * edited `nowcast.yaml` on `skookum`
  * changed `arbutus.cloud*` to `old-arbutus.cloud*` in `skookum:.ssh/config`
  * changed `new-arbutus.cloud*` to `arbutus.cloud*` in `skookum:.ssh/config`
  * added `ufw` rule to allow new `arbutus.cloud` head node IP on `skookum`
  * restarted `manager` for config changes to take effect


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR
  * SalishSeaNowcast



### Week 32

#### Mon 3-Aug-2026

**Statutory Holiday** - BC Day

##### SalishSeaCast

* no Fraser River turbidity obs
* first day of testing on new `arbutus.cloud`
* NEMO `forecast2` run failed on launch
  * no `wwatch3-forecast2` run
* NEMO `nowcast-blue` run failed on launch
* failures were because I forgot to change the MPI decomposition values in `nowcast.yaml` on `arbutus`
* recovery started at ~08:45:
  * tried to run `forecast2` but failed due to missing `nowcast` info in checklist
  * ran `make_forcing_links arbutus nowcast+` to restart automation
    * `watch_NEMO` failed because I forgot to change remote worker IP addresses in `zmq` section of `nowcast.yaml`
      * restarted `manager` and `log_aggregator`
    * `nowcast` run completed
      * `combine` and `gather` failed because `pixi` wasn't found
        * hacked full path for `pixi` into `arbutus:nowcast.yaml`
      * manually ran `combine` and `gather`
    * `download_results arbutus nowcast` success, and `make_plots` too
    * `make_forcing_links ssh arbutus` to restart automation at ~09:41
      * messages flowing between workers & manager
* day's runs finished except for time series plots by 10:30



#### Tue 4-Aug-2026

Worked at ESB

##### SalishSeaCast

* no Fraser River turbidity obs
* `forecast2` runs were successful
* `make_plots wwatch3 forecast publish` failed with a DAP error
* `crop_gribs 12` stalled with 1 unprocessed file
* day's runs finished cleanly in a little under 1h
  * `run_NEMO nowcast` started at 10:29:14,819
  * `watch_NEMO nowcast-green` reported run completed at 11:24:46,430
    * elapsed time ~55m30s
  * 1aug26 runs on old `arbutus`:
    * `run_NEMO nowcast` started at 08:40:00,286
    * `watch_NEMO nowcast-green` reported run completed at 10:45:30,180
      * elapsed time ~2h5m30s


##### Miscellaneous

* MOAD group mtg; see whiteboard


##### NEMO-4.2

* installed Globus Connect Personal on `skookum`:
  * https://docs.globus.org/globus-connect-personal/install/linux/
  * installed without Tkl, so no GUI
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd ~
    curl -LO https://downloads.globus.org/globus-connect-personal/linux/stable/globusconnectpersonal-latest.tgz
    tar xvf globusconnectpersonal-latest.tgz
    # unpacked to globusconnectpersonal-3.2.9/
    cd globusconnectpersonal-3.2.9/
    ./globusconnectpersonal
    ```
    <!-- markdownlint-enable MD031 -->
    * installation details:
      * auth flow to Alliance tagged permissions with skookum
      * set Endpoint Name to `skookum-dlatorne`
      * got endpoint id uuid
    * started server in background with `./globusconnectpersonal -start &`
  * `globus ls "$(globus endpoint local-id)"` gives `ls -1` of my `$HOME` on `skookum`
  * need to add permission lines to `.globusonline/lta/config-paths` to access other dir trees
    * added `/results/,0,1`
  * tested:
    <!-- markdownlint-disable MD031 -->
    ```bash
    globus transfer LiveOcean-uuid:temp_ubc0_2012.10.07_2012.12.31/f2012.12.31_box.nc \
      "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
    ```
    <!-- markdownlint-enable MD031 -->



#### Wed 5-Aug-2026

##### SalishSeaCast

* no preliminary wave forecast figures on website
* 12Z HRDPS forecast was ~1h late
  * `crop_gribs 12` finished at ~09:34
  * `nowcast-blue` run started at ~09:35
  * `nowcast-green` run completed at ~10:36
* Fraser River turbidity obs data stream resumed
* Susan reported `NaN`s `/results2/SalishSea/month-avg.202111/SalishSeaCast_1m_biol_T_20080601_20080630.nc`
  * re-ran `make_averaged_dataset -- month biology --run-date 2008-06-01`
  * Susan reported issue resolved


##### NEMO-4.2

* resumed work on transferring files from LiveOcean `ubc_share` to `/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/`:
  * backgrounded globus server has stopped; restarted It
  * task was still paused
  * logged in to Globus web interface (`globus.org`)
    * was able to see lots more details about task than via the CLI
    * learned that transfer was failing because I had not named the destination file
  * successfully retried with named destination file:
    <!-- markdownlint-disable MD031 -->
    ```bash
    globus transfer LiveOcean-uuid:temp_ubc0_2012.10.07_2012.12.31/f2012.12.31_box.nc \
      "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/f2012.12.31_box.nc
    ```
    <!-- markdownlint-enable MD031 -->
  * discussed next steps with Susan:
    * process 2017-12-31 for her to evaluate:
      <!-- markdownlint-disable MD031 -->
      ```bash
      mkdir /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/20171231/
      export LIVEOCEAN_GLOBUS_UUID=<LiveOcean-uuid>
      globus transfer ${LIVEOCEAN_GLOBUS_UUID}:temp_ubc0_2017.01.01_2017.12.31/f2017.12.31_box.nc \
        "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/20171231/low_passed_UBC.nc
      # edit `nowcast.yaml` to set `temperature salinity.download.dest dir` and `temperature salinity.bc dir`
      # to `/results/forcing/LiveOcean/cas7_t1_x11ab/` tree
      source /SalishSeaCast/SalishSeaNowcast/.env
      pixi run worker make_live_ocean_files -- --run-date 2017-12-31 --debug
      ```
      <!-- markdownlint-enable MD031 -->
      * failed in `salishsea_tools.LiveOcean_grid.make_T()`
        * `ocean_time` has a single float value, not a list to select from with `[:]`
          * why? test `/results/forcing/LiveOcean/downloaded/20171231/low_passed_UBC.nc`
            * in this case `ocean_time` is a 1-element list
        * handled with `try: ... except IndexError: ...`
      * failed in `salishsea_tools.LiveOcean_BCs.interpolate_to_NEMO_depths()`
        * due to `dataset[var_name][0, 0]` shape mismatch
        * debugged with Susan
          * **TODO** Fix abomination ternary assignments in `salishsea_tools.LiveOcean_BCs.interpolate_to_NEMO_depths()`
      * failed in `salishsea_tools.LiveOcean_BCs.prepare_dataset()` re: `time_counter` dimension


##### Miscellaneous

* updated PyCharm to 2026.2,0.1 on `khawla`
  * debugger changed to `debugpy` in 2026.2.0
* helped Dishika with transient "failure to load dynamic module" in VSCode remote on `salish`
  * kernel restart and re-connect solved the issue
* discussed VSCode Jupyter on interactive nodes notes/tutorial with Jose
* emailed Louis with bash loop suggestion for downloading wave files from ERDDAP


##### Dependency Updates

* Squash-merged dependabot PRs to update `setup-micromamba` to 3.1.0 re: feature & docs updates
  * erddap-datasets
  * rwhite/numeric_2024
  * gha-workflows
  * salishsea-site
* Squash-merged `update-pixi-lockfile` PR:
  * moad_tools
* Squash-merged dependabot PRs to update `GitPython` to 3.1.57 re: multiple security vulnerabilities
  * SalishSeaCmd
  * NEMO-Cmd
  * AtlantisCmd
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `cryptography` to 50.0.0 re: Bleichenbacher oracle vulnerability
  * SalishSeaTools
  * moad_tools
  * SalishSeaCmd
  * NEMO_Nowcast
  * NEMO-Cmd
  * salishsea-site
  * Reshapr
  * AtlantisCmd
  * FUN
  * SOG-Bloomcast-Ensemble
  * SalishSeaNowcast
  * cookiecutter-MOAD-pypkg
  * cookiecutter-djl-pypkg



#### Thu 6-Aug-2026

##### SalishSeaCast

* no preliminary wave forecast figures on website


##### Miscellaneous

* Phys Ocgy seminar:
  * Francis Poulin, Waterloo
  * Turbulent Energy Spectra in an Idealized Global Ocean


##### NEMO-4.2

* continued trying to get `make_live_ocean_files` working for files from LiveOcean `ubc_share`
  * fixed abomination ternary in `salishsea_tools.LiveOcean_BCs.interpolate_to_NEMO_depths()`
    with `dataset.z_rho.ndim` instead of `len(dataset.z_rho.shape)`
  * worked on failure in `salishsea_tools.LiveOcean_BCs.prepare_dataset()` re: `time_counter` dimension
    * discovered that 2017-12-31 production LiveOcean file does not have a `z_rho` variable
    * discovered that `ts` is scalar from `ubc_share` files, but 1d array from production
      * solved by suing `numpy.expand_dims(ts, axis=0)` when `ts.ndim == 0`
* **TODO**
  * incorporate the changes from uncontrolled version of `SalishSeaTools` in Pixi env into a branch/PR
  * document how to switch a repo from git-clone to local editable install in `SalishSeaNowcast` docs



#### Fri 7-Aug-2026

##### SalishSeaCast

* no preliminary wave forecast figures on website
  * investigation:
    * logic in `next_workers.after_ping_erddap()` is finding `forecast` run item instead of `forecast2`
      * is this due to changes in run timing?
        * probably: before move to new `arbutus` the checklist was cleared while `wwatch3-forecast2`
          was running; now `make_plots wwatch3 forecast2` would be launched ~15 minutes before checklist
          is cleared
* HRDPS 12Z download finished at ~10:00, ~1.5h late
* `collect_river_data` failed for all 4 USGS rivers


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * NEMO-Cmd


##### SalishSeaNowcast

* stored `git diff` patch files for `salishsea_tools.LiveOcean_BCs` and `salishsea_tools.LiveOcean_grid`
* hacks so that I could work on local editable install of `SalishSeaTools` instead of install from GitHub:
  * had to `pixi remove --pypi salishseatools` to remove pkg from `default` feature because `dev` and `fig-dev`
    features both inherit it from there
  * `pixi add -f dev --pypi --editable 'SalishSeaTools @ /media/doug/warehouse/MEOPAR/tools/SalishSeaTools/'`
    added it to the `dev` feature/env
    * `pixi install -e dev` got rid of GitHub install and replaced it with local editable
* started docs and other updates re: migration to new `arbutus` cloud; PR#493
  * applied shelved changes to deployment docs re: network configuration details
  * updated instances setup
  * updated shared storage setup
  * updated ssh keys setup
  * started updating instances provisioning and configuration


##### SalishSeaTools

* applied patches from above (manually 😞)
* discovered that `LiveOcean_grid.get_basic_info()` is called in `LiveOcean_BCs.load_LiveOcean()` but
  the result is not used
  * tested with the call commented out



#### Sat 8-Aug-2026

##### NEMO-4.2

* Susan checked 31dec17 boundary conditions file generated from LiveOcean `ubc_share` and asked me to confirm units
  of temperature and salinity vs. production file
  * `ubc_share`:
    * temperature: potential temperature in Celsius
    * salinity: practical salinity with no units
  * production:
    * temperature: potential temperature in Celsius
    * salinity: no units, so assumed practical salinity



#### Sun 9-Aug-2026

##### SalishSeaCast

* `make_turbidity_file` failed due to "Anticipated and output hour were consistent"


##### Dependency Updates

* Squash-merged dependabot PRs to update `h2` to 4.4.1 re: request smuggling vulnerability
  * SalishSeaTools
  * salishsea-site
  * MOAD/docs
  * SalishSeaCast/docs
  * moad_tools
  * MoaceanParcels
  * NEMO-Cmd
  * Reshapr
  * SalishSeaCmd
  * AtlantisCmd
  * SOG-Bloomcast-Ensemble
  * FUN
  * NEMO_Nowcast
* Squash-merged dependabot PRs to update `gitpython` to 3.1.58 re: multiple vulnerabilities
  * SalishSeaCmd
  * NEMO-Cmd
  * AtlantisCmd



### Week 33

#### Mon 10-Aug-2026

##### `arbutus` Migration

* removed `ufw` rule to allow old `arbutus.cloud` head node IP on `skookum`
* removed `SalishSeaNEMO-nowcast_id_rsa` key pair from `skookum`
* continued docs and other updates re: migration to new `arbutus` cloud; PR#493
  * updated head node provisioning and configuration
  * updated NFS setup
  * updated compute node provisioning and configuration


##### NEMO-4.2

* emailed Kate re: our progress on transferring and processing day-averaged LiveOcean files from `ubc_share`
* transferred 2012 day-averaged files:
  <!-- markdownlint-disable MD031 -->
  ```bash
  globus transfer ${LIVEOCEAN_GLOBUS_UUID}:temp_ubc0_2012.10.07_2012.12.31/ \
    "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
  # hoped that would created /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/temp_ubc0_2012.10.07_2012.12.31/
  # but it put all the files in /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
  # cleaned up with loops like:
  yyyy=2012; mm=12; for dd in {01..31}; do \
    mkdir ${yyyy}${mm}${dd}; \
    mv f${yyyy}.${mm}.${dd}_box.nc ${yyyy}${mm}${dd}/day_averaged_UBC.nc; \
  done
  # created NEMO boundary condition files (on `khawla`) with loops like:
  for dd in {01..31}; do \
    pixi run -e dev worker make_live_ocean_files -- --run-date 2012-12-${dd} --debug; \
  done
  ```
  <!-- markdownlint-enable MD031 -->


##### SalishSeaTools

* Updated LiveOcean boundary conditions calculation code to handle day-averaged extraction files;
  PR#213 - squash-merged
  * also had to add pass-through of `temperature salinity.download.file name` config item
  * tested using `sshfs` mounts from `skookum` on `khawla`


##### SalishSeaNowcast

* added handling of `temperature salinity.download.file name` config item to `make_live_ocean_files`
  and its test suite; PR#497 - squash-merged


##### Miscellaneous

* Henryk passed on quotes for MOAD server upgrades



#### Tue 11-Aug-2026

Worked at ESB

##### Miscellaneous

* MOAD group mtg; see whiteboard
* more analysis of quotes for MOAD server upgrades:
  * drop 2 x 7.68T SSDs to get closer to Susan's price point
  * change storage configuration to 2 x 6 HDD RAID 6 arrays for more safety during week-long rebuilds
    and to efficiently use Henryk's insistence on 12 drives
  * live with 24T HDDs, giving 2 x 96T storage arrays
  * make `/SalishSeaCast/` a partition on the OS drive of the compute/web/app server so that it is
    independent of the RAID arrays



#### Wed 12-Aug-2026

24h Holter monitor pickup

##### SalishSeaCast

* restarted manager to load config with `old-arbutus` and `orcinus` removed
* email from Parker says LiveOcean will be very delayed due to HPC maintenance
  * `download_live_ocean` timed out at ~12:00
  * persisted 11aug26 boundary conditions file via symlink
  * restarted automation with:
    <!-- markdownlint-disable MD031 -->
    ```bash
    upload_forcing -- arbutus.cloud nowcast+
    upload_forcing -- robot.nibi nowcast+
    upload_forcing -- optimum nowcast+
    ```
    <!-- markdownlint-enable MD031 -->


##### `arbutus` Migration

* continued docs and other updates re: migration to new `arbutus` cloud; PR#493
  * updated host mappings section of `arbutus` deployment docs
* restored `SalishSeaNEMO-nowcast_id_rsa` key pair to `skookum` because it is still needed for
  `upload_forcing optimum`


##### XIOS-2

* pushed change to uncomment `#include <cstdint>` in `extern/remap/src/earcut.hpp`
  * This is necessary for successful compilation with GCC-13 on the 2026 arbutus.cloud.
  * It was also successfully tested with GCC-12 on the Alliance HPC clusters.
  * Further justification: `#include <cstdint>` is present in several other `extern/` code files.


##### XIOS-ARCH

* pushed update of `arch-GCC_ARBUTUS.fcm`


##### Miscellaneous

* experienced ssh-agent issue in VSCode remote ssh session that I saw before and Becca reported a
  couple of weeks ago:
  * reminded me tmux ssh agent issue that arises on reconnect
  * found https://github.com/microsoft/vscode-remote-release/issues/7859 that confirms issue is similar
  * resolved agent  issue with:
    <!-- markdownlint-disable MD031 -->
    ```bash
    # vscode SSH_AUTH_SOCK fix
    (test -L $SSH_AUTH_SOCK && (
        test -S $(readlink $SSH_AUTH_SOCK) && \
            ln -sf $(ls -1rtd /tmp/ssh-*/* | tail -1 | xargs) $SSH_AUTH_SOCK
    )) || ln -sf $(ls -1rtd /tmp/ssh-*/* | tail -1 | xargs) $SSH_AUTH_SOCK
    ```
    <!-- markdownlint-enable MD031 -->



#### Thu 13-Aug-2026

24h Holter monitor drop-off

##### SalishSeaCast

* `crop_gribs 12` stalled until 11:34 waiting for 1 unprocessed file
* `download_live_ocean` timed out at 12:34
  * file was available at 14:28
  * re-ran manually to restart automation


##### NEMO-3.6

* pushed update of `arch-GCC_ARBUTUS.fcm`:
  * update compiler names
  * add `-fallow-argument-mismatch` Fortran compiler flag to resolved compile errors that I didn't
    keep good notes about other than GCC-13 is stricter than GCC<=12.
  * Drop `-lstdc++` loader flag because it is included in the place it needs to be in `%XIOS-LIB`
    and having it twice breaks the build.
  * Updated `ar` flags to match those used on Alliance HPC clusters.
  * Change `make` to `gmake`.


##### Miscellaneous

* discussed quotes for MOAD server upgrades with Susan:
  * file server quote is good to go
  * agreed to ask Henryk for 1 more iteration on compute server to get closer to Susan's price point:
    * drop 2 x 7.68T SSDs
    * change from 2x24 core processors to 1x32 cores
* discussed Louis's latest question about wind direction in wwatch3 files w/ Susan


##### NEMO-4.2

* `ubc_share` collection available again after UW HPC maintenance
* transferred 2013 day-averaged files:
  <!-- markdownlint-disable MD031 -->
  ```bash
  globus transfer ${LIVEOCEAN_GLOBUS_UUID}:temp_ubc0_2013.01.01_2013.12.31/ \
    "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
  # moved files from /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/ with:
  yyyy=2013; for mm in {01..12}; do \
    for dd in {01..31}; do \
      mkdir ${yyyy}${mm}${dd}; \
      mv f${yyyy}.${mm}.${dd}_box.nc ${yyyy}${mm}${dd}/day_averaged_UBC.nc; \
    done
  done
  # removed empty directories created above with:
  fd -te -td -x rm -d
  # created NEMO boundary condition files (on `khawla`) with loops like:
  yyyy=2013; for mm in {01..12}; do \
    for dd in {01..31}; do \
      pixi run -e dev worker make_live_ocean_files -- --run-date ${yyyy}-${mm}-${dd} --debug; \
    done
  done
  ```
  <!-- markdownlint-enable MD031 -->


##### `arbutus` Migration

* continued docs and other updates re: migration to new `arbutus` cloud; PR#493
  * updated GitHub repo clones section of `arbutus` deployment docs
  * updated XIOS-2 build section of `arbutus` deployment docs
  * updated NEMO-3.6 build section of `arbutus` deployment docs
  * updated wwatch3-5.16 build section of `arbutus` deployment docs



#### Fri 14-Aug-2026

##### SalishSeaCast

* `get_onc_ferry` failed due to array length mismatch
* `download_live_ocean` timed out at 11:47
  * re-ran it manually at 11:51; success at 13:16


##### NEMO-4.2

* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` late-2012 and 2013 files
  to `nibi` for Tall to test
  <!-- markdownlint-disable MD031 -->
  ```bash
  ssh nibi mkdir -p /project/def-allen/SalishSea/forcing/LiveOcean/cas7_t1_x11ab/
  cd /results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/
  time rsync -rLtv LiveOcean_v201905_y201[23]*.nc nibi:/project/rrg-allen/SalishSea/forcing/LiveOcean/cas7_t1_x11ab/
  ```
  <!-- markdownlint-enable MD031 -->
  * posted news to #alliance-hpc
* transferred 2014 day-averaged files from `ubc_share` collection to `/results/forcing/` and processed
  them into NEMO boundary conditions files:
  <!-- markdownlint-disable MD031 -->
  ```bash
  globus transfer ${LIVEOCEAN_GLOBUS_UUID}:temp_ubc0_2014.01.01_2014.12.31/ \
    "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
  # moved files from /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/ with:
  yyyy=2014; for mm in {01..12}; do \
    for dd in {01..31}; do \
      mkdir ${yyyy}${mm}${dd}; \
      mv f${yyyy}.${mm}.${dd}_box.nc ${yyyy}${mm}${dd}/day_averaged_UBC.nc; \
    done
  done
  # removed empty directories created above with:
  fd -te -td -x rm -d
  # created NEMO boundary condition files (on `khawla`) with loops like:
  yyyy=2014; for mm in {01..12}; do \
    for dd in {01..31}; do \
      pixi run -e dev worker make_live_ocean_files -- --run-date ${yyyy}-${mm}-${dd} --debug; \
    done
  done
  ```
  <!-- markdownlint-enable MD031 -->
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2014 files to `nibi`:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/
  time rsync -rLtv LiveOcean_v201905_y2014*.nc nibi:/project/rrg-allen/SalishSea/forcing/LiveOcean/cas7_t1_x11ab/
  ```
  <!-- markdownlint-enable MD031 -->
* transferred 2015 day-averaged files from `ubc_share` collection to `/results/forcing/` and processed
  them into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2015 files to `nibi`


##### `arbutus` Migration

* started shut-down and cleanup of `old-arbutus`:
  * shut down all instances except `nowcast0`
  * deleted all instances except `nowcast0` and `nowcast1`
* continued docs and other updates re: migration to new `arbutus` cloud; PR#493
  * updated Python Packages section of `arbutus` deployment docs
  * updated NEMO Runs Directory section of `arbutus` deployment docs
  * updated Managing Compute Nodes section of `arbutus` deployment docs
  * updated `arbutus.cloud` and OpenStack URLs in `arbutus` deployment docs
  * updated `skookum` deployment docs:
    * add back `tools` repo clone
    * update Pixi & packages section
    * update Nowcast Runs Directory section
    * update ssh Keys and Config section
  * updated `nowcast.yaml`:
    * change automation key for `arbutus` from RSA to ed25519
    * change MPI decomposition values from 11x18 to 10x17
    * change to `pixi run ...` for `salishsea` command in wave forecast config section
    * changed logging config IP addresses to new `arbutus` head node public IP address
    * change to `/home/ubuntu/.pixi/bin/pixi run ...` for `salishsea` command
  * updated `run_NEMO` worker and its tests:
    * changed `mpirun` command to drop deprecated flags and change order of `nemo.exe` and `xios_server.exe`
      to match current OpenMPI standard
    * changed MPI decomposition values from 11x18 to 10x17 in some tests where I missed it
  * updated `ww3_hindcast.yaml` config file to match relevant updates in `nowcast.yaml`
  * deployed branch to `arbutus` and `skookum` for testing
    * restarted `manager` and `log_aggregator` to load updated `nowcast.yaml`



#### Sat 15-Aug-2026

##### SalishSeaCast

* `make_live_ocean_files` failed because I didn't update the lockfile to use the latest version of
  `salishsea_tools` that includes changes to work with day-averaged LiveOcean extractions
  * recovery:
    * `pixi update salishseatools` on `skookum`
    * `make_live_ocean_files`



#### Sun 16-Aug-2026

##### SalishSeaCast

* smooth operation


##### `arbutus` Migration

* continued docs and other updates re: migration to new `arbutus` cloud; PR#493



### Week 34

#### Mon 17-Aug-2026

##### SalishSeaCast

* HRDPS 12Z was late; `collect_weather 12` finished at ~09:40


##### Miscellaneous

* help Becca with various import errors running headless jupyter on an interactive node on `fir`
  * eventually realized that it was a node config issue
  * Jose taught us about `salloc --exclude`



#### Tue 18-Aug-2026

Worked at ESB

##### NEMO-4.2

* transferred 2016 day-averaged files from `ubc_share` collection to `/results/forcing/` and processed
  them into NEMO boundary conditions files:
  <!-- markdownlint-disable MD031 -->
  ```bash
  globus transfer ${LIVEOCEAN_GLOBUS_UUID}:temp_ubc0_2016.01.01_2016.12.31/ \
    "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
  # moved files from /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/ with:
  yyyy=2016; for mm in {01..12}; do \
    for dd in {01..31}; do \
      mkdir ${yyyy}${mm}${dd}; \
      mv f${yyyy}.${mm}.${dd}_box.nc ${yyyy}${mm}${dd}/day_averaged_UBC.nc; \
    done
  done
  # removed empty directories created above with:
  fd -te -td -x rm -d

  # created NEMO boundary condition files (in tmux session on `skookum`) with loops like:
  yyyy=2016; for mm in {01..12}; do \
    for dd in {01..31}; do \
      pixi run worker make_live_ocean_files -- --run-date ${yyyy}-${mm}-${dd} --debug; \
    done
  done
  ```
  <!-- markdownlint-enable MD031 -->
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2016 files to `nibi`:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/
  time rsync -rLtv LiveOcean_v201905_y2016*.nc nibi:/project/rrg-allen/SalishSea/forcing/LiveOcean/cas7_t1_x11ab/
  ```
  <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* MOAD group mtg; see whiteboard
* sent email to Alliance support re: Becca's issue on `fir` interactive node `fc30670` yesterday
  * got a reply William Lulashnyk confirming that `fc30670` was bad and has been drained
  * he also offered `sinfo -o "%.10N %.15T %.10O [%.8G] - %E" -n <node>` as a command that might show bad node states



#### Wed 19-Aug-2026

##### SalishSeaCast

* `upload_forcing forecast2` failed because I forgot to change LiveOcean path/file names back in production
  `nowcast.yaml` after processing 2016 `cas7_t1_x11ab` files


##### NEMO-4.2

* reviewed Susan and Kate's emails re: `cas7_t1_x11ab` files:
  * our collection of low-pass filtered started on 2024-08-25
  * day-averaged files for 2012-10-07 to 2023-12-31
  * low-pass filtered re-runs for 2017 and 2024
  * TODO:
    * need Susan to decide if we want to use day-averaged or low-pass filtered for 2017
      * Susan chose day-averaged
    * process 2018-2023 day-averaged
    * process 2024-01-01 to 2024-08-24 low-pass filtered
      * decide how we bridge from 2024-08-24 low-pass filtered to 2024-08-25 production (also l-pf)
        * agreed to copy 2024-08-25 onward into `cas7_t1_x11ab` and change production to point there
          going forward
* transferred 2017 day-averaged files from `ubc_share` collection to `/results/forcing/` and processed
  them into NEMO boundary conditions files:
  <!-- markdownlint-disable MD031 -->
  ```bash
  export LIVEOCEAN_GLOBUS_UUID=...
  globus transfer ${LIVEOCEAN_GLOBUS_UUID}:temp_ubc0_2017.01.01_2017.12.31/ \
    "$(globus endpoint local-id)":/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/
  # moved files from /results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/ with:
  yyyy=2017; for mm in {01..12}; do \
    for dd in {01..31}; do \
      mkdir ${yyyy}${mm}${dd}; \
      mv f${yyyy}.${mm}.${dd}_box.nc ${yyyy}${mm}${dd}/day_averaged_UBC.nc; \
    done
  done
  # removed empty directories created above with:
  fd -te -td -x rm -d
  # created NEMO boundary condition files (in tmux session on `skookum`) with loops like:
  yyyy=2017; for mm in {01..12}; do \
    for dd in {01..31}; do \
      pixi run worker make_live_ocean_files -- --run-date ${yyyy}-${mm}-${dd} --debug; \
    done
  done
  ```
  <!-- markdownlint-enable MD031 -->
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2017 files to `nibi`:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/
  time rsync -rLtv LiveOcean_v201905_y2017*.nc nibi:/project/rrg-allen/SalishSea/forcing/LiveOcean/cas7_t1_x11ab/
  ```
  <!-- markdownlint-enable MD031 -->
* restored `nowcast.yaml` for tomorrow's production


##### Dependency Updates

* Squash-merged dependabot PRs to update `setup-micromamba` to 3.2.1 re: feature & bug fix updates
  * erddap-datasets
  * rwhite/numeric_2024
  * gha-workflows
  * salishsea-site
* Squash-merged dependabot PRs to update `setup-pixi` to 0.10.1 re: dependency updates
  * moad_tools
  * gha-workflows
  * AtlantisCmd
* Squash-merged `update-pixi-lockfile` PR:
  * Reshapr
  * gha-workflows
* Squash-merged dependabot PR to update `action-sphinx-docs-to-gh-pages` to 3.0.0 re: feature & bug fix updates
  * rwhite/numeric_2024
* Squash-merged dependabot PR to update `JupyterLab` to 4.5.10 re: multiple vulnerabilities
  * erddap-datasets


##### `arbutus` Migration

* continued docs and other updates re: migration to new `arbutus` cloud; PR#493
  * added `cron` jobs on `arbutus` to remove old results and wwatch3 current and wind forcing files:
    <!-- markdownlint-disable MD031 MD013 -->
    ```text
    # m h  dom mon dow   command
      0 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 30d . /nemoShare/MEOPAR/SalishSea/nowcast/ -x rm -rf
      5 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 30d . /nemoShare/MEOPAR/SalishSea/nowcast-green/ -x rm -rf
    10 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 20d . /nemoShare/MEOPAR/SalishSea/forecast/ -x rm -rf
    15 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 15d . /nemoShare/MEOPAR/SalishSea/forecast2/ -x rm -rf
    20 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 15d . /nemoShare/MEOPAR/SalishSea/wwatch3-nowcast/ -x rm -rf
    25 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 15d . /nemoShare/MEOPAR/SalishSea/wwatch3-forecast/ -x rm -rf
    30 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type d --changed-before 15d . /nemoShare/MEOPAR/SalishSea/wwatch3-forecast2/ -x rm -rf
    35 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type f --changed-before 15d . /nemoShare/MEOPAR/nowcast-sys/wwatch3-runs/current/ -x rm -f
    40 0  *   *   *     /home/ubuntu/.pixi/bin/fd --type f --changed-before 15d . /nemoShare/MEOPAR/nowcast-sys/wwatch3-runs/wind/ -x rm -f
    ```
    <!-- markdownlint-enable MD031 MD013 -->
  * fixed typos
  * added section to `skookum` deployment docs about firewall rule
  * quieted logging messages from `findlibs` and `gribapi`
  * dropped no longer necessary `xios host` from `run.enabled hosts` config section



#### Thu 20-Aug-2026

Worked at ESB

##### SalishSeaCast

* confirmed that `cron` jobs on `arbutus` worked as expected overnight


##### NEMO-4.2

* transferred 2018 day-averaged files from `ubc_share` collection to `/results/forcing/` and processed
  them into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2018 files to `nibi`:
* restored `nowcast.yaml` for tomorrow's production


##### Miscellaneous

* researched ssh connection multiplexing:
  * https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Multiplexing
  * added `ControlMaster`, `ControlPath` and `ControlPersist` directives to `arbutus.cloud-nowcast`
    ssh config on `skookum` to test in production
  * discovered that multiplexing bypasses 2FA on Alliance hosts when a connection exists
* Phys Ocgy seminar:
  * Dishika
  * Darren
* ice cream for end of Dishika and Darren time with the group


##### `arbutus` Migration

* confirmed that Ubuntu 26.04 is an LTS release
  * it bundles GCC-15.2



#### Fri 21-Aug-2026

##### Miscellaneous

* continued experiments with ssh connection multiplexing:
  * added `ControlMaster`, `ControlPath` and `ControlPersist` directives for all hosts in
    ssh config on `khawla`
  * discovered that multiplexing creates a socket for `git@github.com`
    * presumably for monitoring of repos on GitHub
* created `/results/forcing/LiveOcean/README.md` and `/results/forcing/LiveOcean/cas7_t1_x11ab/README.md`


##### NEMO-4.2

* noticed that Globus personal client launched in background in `tmux` session stays running, unlike
  when it is launched in a terminal session
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2012-2018 files to `rorqual`
* transferred 2019 day-averaged files from `ubc_share` collection to `/results/forcing/` and processed
  them into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2019 files to `nibi` and `rorqual`
* discovered and fixed 3 missing 2012 files
* transferred 2020 day-averaged files from `ubc_share` collection to `/results/forcing/`
  * Globus seems to be struggling
* restored `nowcast.yaml` for tomorrow's production



#### Sat 22-Aug-2026

##### NEMO-4.2

* transfer of 2020 day-averaged files from `ubc_share` collection to `/results/forcing/` finished at
  ~20:50 last night
* processed 2020 files into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2020 files to `nibi` and `rorqual`
* transferred 2021 day-averaged files from `ubc_share` collection to `/results/forcing/`
* restored `nowcast.yaml` for tomorrow's production



#### Sun 23-Aug-2026

Vancouver to Heart Island



### Week 35

#### Mon 24-Aug-2026

Heart Island

Scarlet engine control to bad enough that high speed wasn't possible.


##### Miscellaneous

* uploaded missing 2022 `riverTurbDaily2*` files that Tall reported



#### Tue 25-Aug-2026

Heart Island

Took Hai Yun to Shearwater, towing Scarlet to drop off for service.
Met up with Kristin & Kirk in Shearwater.
James left on the exceptionally busy water taxi to start his journey back to Montréal.
Sailed nearby Shearwater with Kristin.
Thunderstorm in the evening, the 3rd I have experienced on the coast this season - very unusual.


#### Wed 26-Aug-2026

Heart Island

##### `arbutus` Migration

* finished shutdown of old `arbutus`
  * shutdown NFS server
  * unmounted `nemoShare`
  * deleted `nowcast1` and `nowcast0`
  * deleted `nemoShare` volume
  * sent email to `cloud@tech`


#### Thu 27-Aug-2026

Heart Island


#### Fri 26-Aug-2026

Heart Island


#### Sat 26-Aug-2026

Heart Island to Codville Lagoon
Hiked Codville Lagoon trail to Sager Lake and back


#### Sun 30-Aug-2026

Codville Lagoon to Vancouver



### Week 36

#### Mon 31-Aug-2026

##### NEMO-4.2

* processed 2021 files into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2021 files to `nibi` and `rorqual`
* restored `nowcast.yaml` for tomorrow's production


##### SalishSeaCast

* investigated yesterday's `wwatch3/nowcast` failure:
  * `watch_ww3` failed at 09:07:55 but run finished successfully at 09:08:33
  * no download or forecast run due to broken automation chain
  * `download_wwatch3_results nowcast 2026-08-30 --debug` to capture results



## September

<!-- markdownlint-disable MD001 -->
#### Tue 1-Sep-2026
<!-- markdownlint-enable MD001 -->

Worked at ESB

##### SalishSeaCast

* `upload_forcing arbutus nowcast+` failed due to routing issues on `arbutus`


##### Miscellaneous

* MOAD group mtg; see whiteboard
  * moving to Thu 11:00-12:30 next week
* `khawla` failed to reboot after system packages update:
  * error message during update:
    <!-- markdownlint-disable MD031 -->
    ```text
    Failed to update System Packages (__SYSTEM__) from System (packagekit):
    Error while installing package: installed linux-image-7.1.5-76070105-generic package post-installation
    script subprocess returned error exit status 171 (code 58)
    ```
    <!-- markdownlint-enable MD031 -->


##### NEMO-4.2

* transferred 2022 day-averaged files from `ubc_share` collection to `/results/forcing/`
* processed 2022 files into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2022 files to `nibi` and `rorqual`
* restored `nowcast.yaml` for tomorrow's production


##### Dependency Updates

* Squash-merged dependabot PR to update `webob` to 1.8.11 re: open redirect vulnerability
  * salishsea-site
* Squash-merged dependabot PRs to update `setup-pixi` to 0.10.2 re: added `linux-riscv64` support
  * moad_tools
  * gha-workflows
  * AtlantisCmd


#### Wed 2-Sep-2026

##### Miscellaneous

* got `khawla` to boot from previous kernel by holding down space-bar immediately after power-on
  * sent email to System76 for advice


##### SalishSeaCast

* `upload_forcing arbutus forecast2` failed due to routing issues on `arbutus`
* `upload_forcing arbutus nowcast+` succeeded, but `run_NEMO arbutus nowcast` failed due to no run yesterday
  * recovery started at ~11:00:
    <!-- markdownlint-disable MD031 -->
    ```bash
    upload_forcing arbutus nowcast+ 2026-09-01
    # wait for 01sep26 runs to finish
    upload_forcing arbutus nowcast+ 2026-09-02
    ```
    <!-- markdownlint-enable MD031 -->


##### NEMO-4.2

* transferred 2023 day-averaged files from `ubc_share` collection to `/results/forcing/`
* processed 2023 files into NEMO boundary conditions files
* restored `nowcast.yaml` for tomorrow's production
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2023 files to `nibi` and `rorqual`


##### Dependency Updates

* Squash-merged dependabot PRs to update `pip` to 26.2.0 re: doubly-encoded package URLs from malicious
  indexes vulnerability
  * salishsea-site
  * gha-workflows
  * AtlantisCmd
  * moad_tools
  * SalishSeaCmd
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs
  * SalishSeaTools
  * MoaceanParcels
  * Reshapr
  * MOAD/docs
  * NEMO-cmd
  * cookiecutter-MOAD-pypkg
  * NEMO_Nowcast
  * FUN
  * erddap-datasets
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `tornado` to 6.5.8 re: multiple vulnerabilities
  * moad_tools
  * SOG-Bloomcast-Ensemble
  * ECget
  * Reshapr
  * MOAD/docs
  * MoaceanParcels
  * SalishSeaCast/docs
  * SalishSeaTools
  * erddap-datasets
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `mistune` to 3.3.3 re: DoS vulnerability
  * SalishSeaCast/docs
  * ECget
  * SalishSeaTools
  * MoaceanParcels
  * SOG-Bloomcast-Ensemble
  * MOAD/docs
  * erddap-datasets
* Squash-merged dependabot PR to update `setuptools` to 83.0.0 re: `MANIFEST.in` exclusion bypass vulnerability
  * erddap-datasets
* Squash-merged dependabot PR to update `bleach` to 6.4.0 re: URI sanitation vulnerability
  * erddap-datasets
* Squash-merged dependabot PR to update `h2` to 4.4.1 re: request smuggling vulnerability
  * erddap-datasets
  * SalishSeaNowcast
* Squash-merged dependabot PRs to update `gitpython` to 3.1.58 re: multiple vulnerabilities
  * SalishSeaNowcast
* Squash-merged dependabot PR to update `pypdf` to 6.16.1 re: multiple vulnerabilities
  * SalishSeaNowcast
* Squash-merged `update-pixi-lockfile` PR:
  * SalishSeaNowcast


##### `arbutus` Migration

* squash-merged PR#493


##### SalishSeaNowcast

* removed `orcinus-nowcast-agrif` host from config; PR#502 - squash-merged
  * left some skipped tests in `test_run_NEMO_agrif.TestConfig` in anticipation of running AGRIF Again
    in the future
* fixed link to EOAS #optimum-cluster Slack channel that gives 403 error now; PR#503 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#504 - squash-merged
* started planning re-org of repo clones in `SalishSeaCmd/` to that I can use relative paths for editable installs
  in `SalishSeaNowcast/pyproject.toml`



#### Thu 3-Sep-2026

##### NEMO-4.2

* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2023 files to `nibi` and `rorqual`
* transferred 2024 low-pass filtered files from `ubc_share` collection to `/results/forcing/`
  * *02jan24* to 26aug24
* processed 2024 files into NEMO boundary conditions files
* uploaded `/results/forcing/LiveOcean/cas7_t1_x11ab/boundary_conditions/` 2024 files to `nibi` and `rorqual`
* restored `nowcast.yaml` for tomorrow's production


##### Miscellaneous

* got email from Peter at SFU reporting "Too Many Requests: Please make just one request at a time" messages
  from ERDDAP
  * asked him to output of `ip address` on the node that he is requesting from
    * 172.25.42.38
      * not helpful because that's an internal network address



#### Fri 4-Sep-2026

##### `arbutus` Migration

* sent email request for CephFS quota


##### NEMO-4.2

* confirmed that 26aug24 boundary conditions files from Kate and from production differ in size by 6 bytes
  * passed links to Susan for evaluation


##### Miscellaneous

* helped Susan debug her remote jupyter on `salish` issue:
  * looks like a blocked port because it works on `smelt` and `salish`; she wrote a ticket
* investigated Peter's "Too Many Requests: Please make just one request at a time" messages from ERDDAP issue
  * found 206.12.127.34 in too many requests list of `/results/erddap/logs/emailLog2026-09-04.txt`
  * lots of requests for atmos forcing dataset that were taking >10s
    * email top Peter asking if those were his
* updated PyCharm to 2026.2.1 on `khawla`
* email from Alex at System76:
  * `/boot/efi/  partition needs to be increased in size from 512M to 1G
    * recommended way to do that is a clean install from a PoPOS Live Disk


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * moad_tools
* Squash-merged dependabot PRs to update `tornado` to 6.5.8 re: multiple vulnerabilities
  * SOG-Bloomcast


##### moad_tools

* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#158 - squash-merged


##### SalishSeaNowcast

* started changing deps config from installs from GitHub to local, relative path, editable installs; PR#
  * created `/media/doug/warehouse/SalishSeaCast/` on `khawla`
    * moved `SalishSeaNowcast` from `MEOPAR/` to `SalishSeaCast/`
    * added `/media/doug/warehouse/SalishSeaCast/SalishSeaNowcast/.pixi/envs/dev` to `~/home/doug~/.conda/environments.txt`
    * moved `moad_tools` from `MOAD/` to `SalishSeaCast/`
      * added `/media/doug/warehouse/SalishSeaCast/moad_tools/.pixi/envs/dev` to `~/home/doug~/.conda/environments.txt`
      <!-- markdownlint-disable MD031 -->
      ```bash
      pixi remove --pypi moad_tools
      pixi add --pypi --editable 'moad_tools @ ../moad_tools/'
      pixi add -f dev --pypi --editable 'moad_tools @ ../moad_tools/'
      pixi add -f fig-dev --pypi --editable 'moad_tools @ ../moad_tools/'
      pixi install -e dev
      ```
      <!-- markdownlint-enable MD031 -->



#### Sat 5-Sep-2026

##### SalishSeaNowcast

* continued changing deps config from installs from GitHub to local, relative path, editable installs; PR#
  * updated pkg dev and `arbutus` and `skookum` deployment docs re: repo clones
  * moved `NEMO-Cmd` from `MOAD/` to `SalishSeaCast/`
    * added `/media/doug/warehouse/SalishSeaCast/NEMO-Cmd/.pixi/envs/dev` to `~/home/doug~/.conda/environments.txt`
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi remove --pypi nemo-cmd
    pixi add --pypi --editable 'NEMO-Cmd @ ../NEMO-Cmd/'
    pixi add -f dev --pypi --editable 'NEMO-Cmd @ ../NEMO-Cmd/'
    pixi add -f fig-dev --pypi --editable 'NEMO-Cmd @ ../NEMO-Cmd/'
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->


##### NEMO-Cmd

* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#172 - squash-merged
* pinned dependencies in `pyproject.toml` that I missed doing when I migrated the project to Pixi



#### Sun 6-Sep-2026

##### SalishSeaNowcast

* continued changing deps config from installs from GitHub to local, relative path, editable installs; PR#
  * moved `NEMO_Nowcast` from `MOAD/` to `SalishSeaCast/`
    * added `/media/doug/warehouse/SalishSeaCast/NEMO_Nowcast/.pixi/envs/dev` to `~/home/doug~/.conda/environments.txt`


##### NEMO_Nowcast

* added `peter-evans/create-pull-request@*` to 43ravens org Actions > General permissions settings
* added `update-pixi-lockfile` action; PR#111 - squash-merged
* started improving GitHub Actions workflows based on `zizmor` static analysis; PR#112


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * SalishSeaCmd



### Week 37

#### Mon 7-Sep-2026

**Statutory Holiday** - Labour Day

##### NEMO_Nowcast

* finished improving GitHub Actions workflows based on `zizmor` static analysis; PR#112 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#113 - squash-merged


##### SalishSeaNowcast

* continued changing deps config from installs from GitHub to local, relative path, editable installs; PR#505
  * `NEMO_Nowcast`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi remove --pypi nemo-nowcast
    pixi add --pypi --editable 'NEMO_Nowcast @ ../NEMO_Nowcast/'
    pixi add -f dev --pypi --editable 'NEMO_Nowcast @ ../NEMO_Nowcast/'
    pixi add -f fig-dev --pypi --editable 'NEMO_Nowcast @ ../NEMO_Nowcast/'
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->
  * moved `SalishSeaCmd` from `MEOPAR/` to `SalishSeaCast/`
    * added `/media/doug/warehouse/SalishSeaCast/SalishSeaCmd/.pixi/envs/dev` to `~/home/doug~/.conda/environments.txt`
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi remove --pypi salishseacmd
    pixi add --pypi --editable 'SalishSeaCmd @ ../SalishSeaCmd/'
    pixi add -f dev --pypi --editable 'SalishSeaCmd @ ../SalishSeaCmd/'
    pixi add -f fig-dev --pypi --editable 'SalishSeaCmd @ ../SalishSeaCmd/'
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->
  * moved `Reshapr` from `MEOPAR/` to `SalishSeaCast/`
    * added `/media/doug/warehouse/SalishSeaCast/Reshapr/.pixi/envs/dev` to `~/home/doug~/.conda/environments.txt`
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi remove --pypi reshapr
    pixi add --pypi --editable 'Reshapr @ ../Reshapr/'
    pixi add -f dev --pypi --editable 'Reshapr @ ../Reshapr/'
    pixi add -f fig-dev --pypi --editable 'Reshapr @ ../Reshapr/'
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->
  * moved `tools` from `MEOPAR/` to `SalishSeaCast/`
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi remove -f dev --pypi salishseatools
    pixi add --pypi --editable 'SalishSeaTools @ ../tools/SalishSeaTools/'
    pixi add -f dev --pypi --editable 'SalishSeaTools @ ../tools/SalishSeaTools/'
    pixi add -f fig-dev --pypi --editable 'SalishSeaTools @ ../tools/SalishSeaTools/'
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->
* GHA pytest, linkcheck actions and rtd build failing because the lack dependency repo clones
  * can't figure out how to get those envs to use installs from GitHub


##### Reshapr

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#219 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#220 - squash-merged


##### SalishSeaCmd

* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#166 - squash-merged


##### Miscellaneous

* installed cable channels on my desk



#### Tue 8-Sep-2026

##### Miscellaneous

* first day of new weekly schedule:
  * Susan racing w/ Galaxy on Tue morning
  * SPARC on Tue afternoon
  * work at ESB for MOAD mtg & Phys Ocgy seminar on Thu
  * Rita every 2nd Thu
* installed `borgbackup` on `khawla` despite kernel install issues due to full `/boot/efi/`
  * got successful backups on `lizzy` and `smelt`, but they are called `pop-os-2026-09-08*` instead
    of `khawla-2026-09-08*`
* helped Tall sort out warnings and errors from `pixi run` on `nibi`
  * root cause was a CVMFS file system mount issue on the login nodes


##### SalishSeaCast

* LiveOcean was delayed by HPC cluster maintenance:
  * email from Kate warned me
  * `download_live_ocean` timed out at 12:11
  * `upload_forcing` had created symlink at 03:49
  * restarted automation at 12:53 with:
    <!-- markdownlint-disable MD031 -->
    ```bash
    upload_forcing arbutus nowcast+
    upload_forcing optimum nowcast+
    upload_forcing robot.nibi nowcast+
    ```
    <!-- markdownlint-enable MD031 -->



#### Wed 9-Sep-2026

##### Miscellaneous

* ComputeOntario colloquium:
  * Update on the scheduling environment of the national general purpose clusters
  * James Desjardins
    * interface between researchers and staff re: scheduling
    * public interface for Kamil Marcinkowski
  * RAC and dynamic default
  * portal is ground truth; usage relative to target
    * `portal.alliancecan.ca/slurm`
  * staff adapt cluster configs, users adapt job processes and submission params
  * hpc-scheduler game:
    * `hpc-cluster-scheduler.lovable.app`
    * simulators
  * RAC: what is a compute award?
    * sleeping RAC - non-active RAC allocation is added to RAS share
      * dynamic default
      * probably explains why our def is often as good or better than our rrg
  * view job efficiency at `portal.nibi.sharcnet.ca`
  * GLOST and META
    * META manages scheduling inside an allocated job
    * GLOST relies more on SLURM
  * wiki:
    * allocations_and_compute_scheduling page
  * CLI tools:
    * `partition-stats`
    * `scontrol show nodes -o`
  * Python package:
    * `ViewClust`


##### SalishSeaCast

* `upload_forcing robot.nibi` failed for forecast2, nowcast+ and turbidity
  * success on manual re-runs at ~11:35
* tried to backfill LiveOcean extraction for yesterday
  * `download_live_ocean` failed due to no sentinel file, so did an attempt to `curl` the `low_passed_UBC.nc` file


##### SalishSeaNowcast

* continued changing deps config from installs from GitHub to local, relative path, editable installs; PR#505
  * lots of messing around with env deps to try to get docs build, and pytest-with-coverage & sphinx-linkcheck
    workflows to work



#### Thu 10-Sep-2026

North side of house roof repair

##### Miscellaneous

* MOAD group mtg; see whiteboard
* MOAD-IOS modeling meeting:
  * NEMO model of Quatsino Sound; Andy Lin, IOS
* email to Ryan re: Resilient-C and his new Beacons+ project



#### Fri 11-Sep-2026

##### Dependency Updates

* Squash-merged dependabot PRs to update `httpcore2` to 2.10.0 re: Secure WebSocket traffic sent
  without TLS vulnerability
  * AtlantisCmd
  * SOG-Bloomcast-Ensemble
* Squash-merged dependabot PRs to update `httpx2` to 2.12.0 re: multiple security vulnerabilities
  * AtlantisCmd
  * SOG-Bloomcast-Ensemble
* Squash-merged dependabot PRs to update `GitPython` to 3.1.59 re: multiple security vulnerabilities
  * AtlantisCmd


##### SalishSeaNowcast

* decided to abandon changing deps config from installs from GitHub to local, relative path, editable installs;
  PR#505 - closed without merging


##### NEMO-4.2

* confirmed that `/results/forcing/LiveOcean/cas7_t1_x11ab/downloaded/20240826/low_passed_UBC.nc` has
  an `ocean_time` value of `2024-08-26T12:00:00` where as
  `/results/forcing/LiveOcean/downloaded/20240826/low_passed_UBC.nc` has an `ocean_time` value of
  `2024-08-27T12:00:00`
  * sent email to Kate asking her about forecast vs. nowcast date in low-pass filtered files


##### AtlantisCmd

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#146 - squash-merged
* added `peter-evans/create-pull-request@*` to SS-Atlantis org Actions > General permissions settings
* added `update-pixi-lockfile` action; PR#147 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#148 - squash-merged


##### Miscellaneous

* started prep for PoP OS clean install on `khawla`
  * downloaded `pop-os_24.04_amd64_nvidia_27.iso`
  * confirmed its sha256 hash


##### SalishSeaCast/docs

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#98 - squash-merged
* added `update-pixi-lockfile` action; PR#99 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#100 - squash-merged



#### Sat 12-Sep-2026


##### Miscellaneous

* started prep for PoP OS clean installs on `greta` & `lizzy`
  * downloaded `pop-os_24.04_amd64_generic_27.iso`
  * confirmed its sha256 hash
  * created live disk USB key on Transcend 16G
* did clean install of `pop-os_24.04_amd64_generic_27` on `greta`
  * forgot to preserve `borg-backup` passphrase
  * installed `borgbackup` OS package
  * installed `openjdk-21-jre-headless` OS package
  * downloaded and installed `MultiMC`
  * downloaded and installed `1password`


##### AtlantisCmd

* `update-pixi-lockfile` action failed due to repo workflow permissions not being set to allow PR creation
  * deleted branch that action created and re-ran action


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * AtlantisCmd
  * NEMO-Cmd


##### MOAD/docs

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#88 - squash-merged
* added `update-pixi-lockfile` action; PR#89 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#90 - squash-merged



#### Sun 13-Sep-2026

##### MOAD/docs

* started improving GitHub Actions workflows based on `zizmor` static analysis; PR#159



### Week 38

#### Mon 14-Sep-2026

##### SalishSeaCast

* `crop_gribs 12` stalled until 10:27 waiting for 1 unprocessed file
* `collect_river_data` failed for 3 of 4 USGS rivers: Skagit, Snohomish, Greenwater


##### Miscellaneous

* Ocean & Climate Modeling Seminar:
  * Sawyer Brand, Los Alamos -> UofA, Potential Drivers of Ocean Heat Transport into the Arctic on
    Sub-annual Time Scales
    * Fram Strait
    * Self Organizing Maps (SOM) methodology
      * finds climatology patterns, some similarity to PCA
  * Nadiya Shore, The ClimatEx research group: machine learning downscaling and prediction for the
    atmosphere and ocean
    * Adam Monahan group at UVic
    * Generative Adversarial Network (GAN) model for downscaling and storm surge prediction


##### MOAD/docs

* finished improving GitHub Actions workflows based on `zizmor` static analysis; PR#159 - squash-merged


##### SalishSeaNowcast

* Removed version control recording in `run_NEMO.py` and its test cases for SalishSeaCast, UBC-MOAD
  and 43ravens repositories that are installed by Pixi from GitHub. Git status information for is
  not available for `pixi add --pypi --git ...` installations; PR#506 - squash-merged


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * Reshapr


##### SOG-Bloomcast-Ensemble

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#146 - squash-merged
* added `update-pixi-lockfile` action; PR#147 - squash-merged
* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#148 -


##### cookiecutter-analysis-repo

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#50 - squash-merged


##### SOG-code-collab

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#1 - squash-merged


##### erddap-datasets

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#105 - squash-merged



#### Tue 15-Sep-2026

##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * NEMO_Nowcast


##### MoaceanParcels

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#119 - squash-merged


##### SalishSeaTools

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#217 - squash-merged


##### salishsea-site

* improved GitHub Actions workflows based on `zizmor` static analysis; PR#177 - squash-merged
  * `deployment` action failed when PR was merged



#### Wed 16-Sep-2026

SportsCardiologyBC CPET

##### SalishSeaCast

* `upload_forcing robot.nibi` failed for `forecast2`, `nowcast+`, and `turbidity`


##### salishsea-site

* investigated `deployment` action failure after PR#177 merge:
  * messed around with syntax for passing secrets and deployment script path to `ssh-action` until
    I got something that worked and was acceptable to `zizmor`


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * gha-workflows
* Squash-merged dependabot PRs to update `setuptools` to 83.0.0 re: `MANIFEST.in` exclusion bypass vulnerability
  * SOG-forcing
* Squash-merged dependabot PRs to update `pip` to 26.2.0 re: multiple vulnerabilities
  * SOG-forcing
  * SOG-Bloomcast


##### erddap

* email from Peter reporting that he is still seeing the "Too many requests" messages
  * increased `ipAddressMaxRequests` from 15 to 25 in `erddap-datasets/datasets.xml`
  * restarted `tomcat`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo su - tomcat
    /opt/apache-tomcat-10.1.40/bin/shutdown.sh
    # wait for down report from UptimeRobot
    /opt/apache-tomcat-10.1.40/bin/startup.sh
    ```
    <!-- markdownlint-enable MD031 -->



#### Thu 17-Sep-2026

##### SalishSeaCast

* `crop_gribs 12` stalled with 1 unprocessed file


##### Miscellaneous

* MOAD group mtg; see whiteboard
* started looking at updated compute server quote from Hypertec and new quotes from System76
  * Hypertec only reduced the price by ~C$3600 for changing from 2x24 to 2x16 cores and removing 2x8T SSDs
    * SSDs alone are valued at C$4-6k each
    * asked Henryk to Confirmed
  * System76 provided 2 quotes:
    * Eland Pro server:
      * 32 cores
      * 384G RAM
      * 2x500GT PCIe M.2 SSD OS drive
      * 2x8T PCIe M.2 SSD cache/tmp drives
      * ~US$78,000
    * Thelio Mega tower
      * 32 cores
      * 512G RAM
      * 1T PCIe M.2 SSD OS drive
      * 2x8T PCIe M.2 SSD cache/tmp drives
      * 4G NVIDIA A400 GPU
      * ~US$48,000


##### erddap

* email from Peter reporting that things did not change for him after yesterday's restart
  * realized that the increased `ipAddressMaxRequests` from 15 to 25 in `erddap-datasets/datasets.xml`
    change that I made was in `prefix.xml`, not `datasets.xml`
    * made the change effective and emailed Peter again
  * also prepared the possibility of allowing unlimited requests from `fir`



#### Fri 18-Sep-2026

Vancouver to Montréal



#### Sat 19-Sep-2026

Montréal

* Cycling in Montréal with James; ~70 km
  * Alt to Boulangerie les Co'pains d'abord (near Saint-Denis & Rachael),
    navigating along and across the time trail courses
  * Boulangerie les Co'pains d'abord to Lachine Canal, along the canal to its west end at
    Rene Levesque Park, then back along the St. Lawrence
  * early dinner at Le Boucan Smokehouse on Notre-Dame
    * ribs, brussels sprouts and potato salad
  * Le Boucan to James' place (via McGill campus) and back to the Alt



#### Sun 20-Sep-2026

Montréal

* watched elite women's and men's time trials at Rue de la Commune & Rue Mcgill
* dinner at Cafe Viet Epicerie:
  * barbecue pork bahn mi and wonton soup for me
  * tuna rice bowl for Susan



### Week 39

#### Mon 21-Sep-2026

Montréal

* watched U23 women's time trial at Rue de la Commune & Rue Mcgill
* watched U23 men's time trial at Parc Jeanne-Mance
* dinner at Rotisserie La Lune:
  * Quebecois take on caprese salad
    * heritage tomatoes, cheese curds, tomato water dressing
  * half rotisserie chicken, fries & cold slaw
  * corn and salted caramel sundae
  * very cool balance of simple food at the core of the menu with creative sides and desserts
  * excellent service
  * hard to decide if this or Monarque was the best meal



#### Tue 22-Sep-2026

Montréal

* watched mixed TTT relay & junior men's time trial at Rue de la Commune & Rue Mcgill
* watched junior women's time trial at Rue de la Commune & Place Royale
* dinner at Joe Beef:
  * escargot
  * lobster spaghetti
  * rabbit, pork & carrot sausages; best of the dishes
  * fruit Paris-Brest


##### SalishSeaCast

* `collect_river_data` failed for all USGS rivers



#### Wed 23-Sep-2026

Montréal

* no racing; transition day between time trails and road races
* cycled most of the river/islands part of the TT loop, no circuit of the F1 courses
* dinner at SHAY:
  * lebanese tapas
  * very friendly waitress


##### SalishSeaCast

* `collect_river_data` failed for some USGS rivers



#### Thu 24-Sep-2026

Montréal

* watched women's U23 and men's junior road race from grandstand
* dinner at l'Express:
  * gravlax salad
  * quiche and salad for Susan
  * corn & chorizo risotto for me
  * raspberry sorbet and truffle for Susan, apple and peach cobbler for me
  * very well executed French brasserie meal but nothing particularly outstanding


##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `make_turbidity_file` failed due to insufficient obs



#### Fri 25-Sep-2026

Montréal

* watched men's U23 and women's junior road race from grandstand
* dinner at Roman Pie Pizza:
  * tasty, innovative pizza squares
* dessert at Patisserie Ol' Sweet:
  * Hungarian pastry rolled into a cone
    * peanut butter and banana for me
    * pistachio and strawberries for Susan


##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `make_turbidity_file` failed due to insufficient obs



#### Sat 26-Sep-2026

Montréal

* women's elite road race
* dinner at Monarque
  * mushrooms
  * salad nicoise for Susan, rabbit schnitzel with salad for me
  * panna cota with blueberries
  * espresso martini shots from the couple beside us
  * excellent waiter, perhaps the best meal we had (toss up with La Lune), definitely return


##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `make_turbidity_file` failed due to insufficient obs
* automation failed at end of NEMO forecast run
  * manager didn't acknowledge run completed message from `watch_NEMO forecast`
  * restarted log_aggregator
  * restarted message_broker
  * killed `watch_NEMO forecast` and expected messages appeared in log
  * ran `download_results forecast` manually to restart post-processing
  * ran `upload_forcing turbidity` manually to restart NEMO automation
  * ran `make_ww3_wind_file forecast` manually
  * ran `make_ww3_current_file forecast` manually to start wwatch3 runs



#### Sun 27-Sep-2026

Montréal

* men's elite road race
* early dinner at Mano Conruto
  * caesar salad
  * spaghetti w/ pesto for Susan, campanella with bolognese for me
  * tiramisu for Susan, pistachio cream cake for me


##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `make_turbidity_file` failed due to insufficient obs



### Week 40

#### Mon 28-Sep-2026

Montréal to Vancouver


##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `make_turbidity_file` failed due to insufficient obs


##### Dependency Updates

* Squash-merged dependabot PRs to update `soupsieve` to 2.9.0 re: memory exhaustion & ReDoS vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
* Squash-merged dependabot PRs to update `anyio` to 4.14.2 re: indefinite blocking & TLS spoofing vulnerabilities
  * SalishSeaTools
  * salishsea-site
  * MoaceanParcels
  * FUN
* Squash-merged dependabot PRs to update `codecov-action` to 7.1.1 re: maintenance updates
  * gha-workflows
  * AtlantisCmd
* Squash-merged dependabot PRs to update `hpack` to 4.2.0 re: runaway computation vulnerability
  * MoaceanParcels
  * salishsea-site
  * SalishSeaTools
  * FUN



#### Tue 29-Sep-2026

##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `make_turbidity_file` failed due to insufficient obs
* `crop_gribs 12` stalled until ~10:28 waiting for 1 unprocessed file


##### Dependency Updates

* Squash-merged dependabot PRs to update `soupsieve` to 2.9.0 re: memory exhaustion & ReDoS vulnerabilities
  * erddap-datasets
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `anyio` to 4.14.2 re: indefinite blocking & TLS spoofing vulnerabilities
  * erddap-datasets
* Squash-merged dependabot PRs to update `hpack` to 4.2.0 re: runaway computation vulnerability
  * erddap-datasets



#### Wed 30-Sep-2026

**Statutory Holiday** - Truth & Reconciliation Day

##### SalishSeaCast

* `make_ssh_files forecast2` didn't completed
  * no forecast2 runs
* `collect_river_data` failed for Fraser River
* `collect_river_data` failed for Nisqually River
* `make_ssh_files nowcast` didn't completed
  * re-ran it manually in debug mode with no trouble but Pixi did an environment update
  * `make_runoff_file` wasn't launched
* `make_live_ocean_files` didn't run
* `crop_gribs 12` stalled until ~10:26 waiting for 1 unprocessed file
* re-ran `make_ssh_files nowcast` manually to restart automation when `grib_to_netcdf nowcast+` finished
  * race condition management was waiting for `make_live_ocean_files`
* re-ran `make_live_ocean_files` manually to restart automation


##### `arbutus` Migration

* started setup of `arbutus` instances using Ubuntu 26.04 and CephFS shared storage; PR#
  * created `nowcast0-26.04` head node instance
  * created `nowcast1-26.04` compute node instance
  * couldn't create CephFS share due to quota exceeded:
    * sent email to Philip Chen at Alliance cloud support


##### NEMO-4.2

* started looking at files from Michael in `salish:/home/mdunphy/SS500_42/`
  * learned from `namelist_cfg`:
    * new option in `namrun` to use XIOS to read restart file
    * new option in `namrun` to use XIOS to write no, single, or multiple (file per core?) restart files
    * new option in `nammpp` to list best domain decompositions (with land domains suppression)
    * new land/sea make filename column in tables like surface forcing, boundary conditions, etc.
* questions:
  * what version/sha of XIOS did he use?
  * are cpp keys still a thing? if so, what did he use?


##### MOAD/docs

* updated remote Jupyter docs for Alliance clusters based on notes in Slack DM from Jose; PR#91
  * fixed some redirected and broken links found by Sphinx linkcheck



## October

<!-- markdownlint-disable MD001 -->
#### Thu 1-Oct-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* `collect_river_data` failed for Fraser River
* `crop_gribs 12` stalled until ~10:32 waiting for 1 unprocessed file


##### Miscellaneous

* Cloud RAC Information session:
  * Eduardo Fuenmayor, host
  * Jeff Albert, UVic, cloud architect
  * slides and recording will be available at https://docs.alliancecan.ca/wiki/Resource_Allocation_Competition
  * flavor changes:
    * persistent: "p"
      * over-committed 10:1
      * redundant hypervisors, high availability
    * base compute: "cb"
      * 1:1 core mapping
      * fast NVMe ephemeral storage on hypervisor
      * intended to be safely preempted
      * **24 and 32 core flavors exist**
    * memory-optimized compute: "cm"
      * similar to cb with higher memory per core
    * vGPU flavors exists
  * lifecycle changes:
    * remove data within 1 year of project or role expiry
    * **walltime limits for compute flavor instances**
      * coming soon
      * probably on the order of 90 days
    * shelving of shutdown instances
      * build instances based on volumes
    * new access agreement
    * multi-factor authentication for web dashboard and API (via app credentials)
  * what technical reviewers are looking forward:
    * what makes cloud best fit vs HPC
    * how requested resources enable the proposed outcome
    * how confident is the resource counts request
    * how is good utilization of resources ensured
    * security and expertise:
      * **VM management and security plan provided**
        * patch and update cycle
      * team has expertise
      * access to regional or institutional ARC support
    * progress reports for RPPs:
      * is the platform online and serving users?
      * are allocated resources being used at or near capacity?
      * is security plan being carried out?
      * is the project ongoing after end of allocation?
* MOAD group mtg; see whiteboard


##### `arbutus` Migration

* continued setup of `arbutus` instances using Ubuntu 26.04 and CephFS shared storage; PR#
  * got email reply from Philip Chen at Alliance cloud support
    * he reset the quota and asked me to try creating the share again
  * successfully created 1100G share named `SalishSeaCast`



#### Fri 2-Oct-2026

##### SalishSeaCast

* Fraser River discharge data stream resumed on 1oct
* `collect_river_data` failed for Skagit & Greenwater rivers


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * SalishSeaNowcast


##### `arbutus` Migration

* continued setup of `arbutus` instances using Ubuntu 26.04 and CephFS shared storage; PR#
  * created read-write access rule for CephFS share
  * provisioned and configured 26.04 head node `nowcast0-26.04`
    * `gcc-15`
    * `openmpi-5.0.10`
    * `netcdf-4.9.3`
  * figured out CephFS configuration for 26.04 head node, including auto-mount
  * provisioned and configured 26.04 compute node `nowcast1-26.04`, including CephFS with auto-mount
    * captured compute node snapshot image `compute-26.04-cb16-60gb-560-02oct26`
  * launched `nowcast2-26.04` from snapshot
  * created `.ssh/config` and `~/mpi_hosts` on `nowcast0-26.04`
  * set up temporary proxy jump through `arbutus.cloud` to `nowcast0-26.04`
  * cloned repos
  * built XIOS-2
  * built NEMO configs
  * installed Pixi
  * installed SalishSeaNowcast environment
  * set up `logs/` and `runs/` directories
  * rsync-ed forcing and results trees from `nowcast0` shared storage volume to `nowcast0-26.04` CephFS storage



#### Sat 3-Oct-2026

##### SalishSeaCast

* `collect_weather 12 2.5km` was ~1h late
* `crop_gribs 12` stalled until ~11:27 waiting for 1 unprocessed file



#### Sun 4-Oct-2026

##### SalishSeaCast

* `crop_gribs 00` failed due to directory creation race condition
  * re-ran manually at ~19:20



### Week 41

#### Mon 5-Oct-2026

##### SalishSeaCast

* `grib_to_netcdf nowcast+` failed due to missing 00 file
  * probably because I re-ran `crop_gribs 00` after its failure yesterday too late
    * confirmed
  * recovery started at ~09:15:
    <!-- markdownlint-disable MD031 -->
    ```bash
    crop_gribs 00 --backfill
    grib_to_netcdf nowcast+
    upload_forcing arbutus nowcast+
    upload_forcing optimum nowcast+
    upload_forcing robot.nibi nowcast+
    ```
    <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* monthly NEMO seminar:
  * Raisha on Atlantis
  * Lina Garcia Suarez, Dal
    * Coastal biogeochemical responses to shifting physical conditions in the northwest North Atlantic Ocean
* continued email conversation with Marysa about Pixi on fir


##### SalishSeaNowcast

* continued setup of `arbutus` instances using Ubuntu 26.04 and CephFS shared storage; PR#
  * discovered that `nowcast0-26.04` was "evacuated" at 01:12 UTC on 4oct
    * new instance is pristine ☹️
    * re-configured it from scratch
  * test run fails on launch with `node-died` error
    * re-c1x15 decomposition with `land processor elimination` commented out
  * test run fails on launch with `node-died` error


##### MOAD/docs

* finished updating remote Jupyter docs for Alliance clusters based on notes in Slack DM from Jose; PR#91
  * changed local and `salish` terminal commands to use Pixi
* dropped `zzz_archival_docs/hg_version_control.rst` due broken links and we no longer use `hg`; PR#93
* dropped section about migration from `XIOS-1` to `XIOS-2`; PR#94


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * MOAD/docs
  * moad_tools



#### Tue 6-Oct-2026

##### SalishSeaCast

* `collect_river_data` failed for Skagit River
* Henryk rebooted `skookum` at 15:40 because it was stuck rebuilding the `/results` RAID
  * started getting all the things restarted at ~18:10:
    * started `tomcat` to bring ERDDAP up
      <!-- markdownlint-disable MD031 -->
      ```bash
      sudo su - tomcat
      /opt/apache-tomcat-10.1.40/bin/startup.sh
      ```
      <!-- markdownlint-enable MD031 -->
    * started website
      <!-- markdownlint-disable MD031 -->
      ```bash
      mamba activate /SalishSeaCast/salishsea-site-env
      supervisord --configuration /SalishSeaCast/salishsea-site/supervisord-prod.ini
      mamba deactivate
      ```
      <!-- markdownlint-enable MD031 -->
    * started automation:
      <!-- markdownlint-disable MD031 -->
      ```bash
      cd /SalishSeaCast/SalishSeaNowcast/
      source .env
      pixi run supervisord --configuration /SalishSeaCast/SalishSeaNowcast/config/supervisord.ini
      ```
      <!-- markdownlint-enable MD031 -->
    * started workers to move forward:
      <!-- markdownlint-disable MD031 -->
      ```bash
      pixi run worker collect_weather -- 00 2.5km &
      pixi run worker crop_gribs -- 00 --fcst-date 2026-10-07 &
      ```
      <!-- markdownlint-enable MD031 -->



#### Wed 7-Oct-2026

##### Dependency Updates

* Squash-merged dependabot PRs to update `urllib3` to 2.8.0 re: infinite loop vulnerability
  * SalishSeaTools
  * cookiecutter-MOAD-pypkg
  * salishsea-site
  * MoaceanParcels
  * FUN
  * erddap-datasets
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `virtualenv` to 21.7.11 re: multiple vulnerabilities
  * SalishSeaTools
  * cookiecutter-MOAD-pypkg
  * salishsea-site
  * MoaceanParcels
  * FUN
  * erddap-datasets
  * SOG
  * SOG-forcing
* Squash-merged `pre-commit` auto-update PRs re: `black` 26.10.0
  * NEMO_Nowcast
  * SalishSeaCmd
  * salishsea-site
  * NEMO-Cmd
  * SalishSeaTools
  * MoaceanParcels
  * cookiecutter-MOAD-pypkg
  * SOG-Bloomcast-Ensemble
  * SalishSeaNowcast
  * gha-workflows
  * Reshapr
  * moad_tools
  * erddap-datasets
  * AtlantisCmd
* Squash-merged dependabot PR to update `mako` to 1.4.2 re: path traversal vulnerability
  * salishsea-site
* Squash-merged dependabot PRs to update `tornado` to 6.5.9 re: multiple vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
  * erddap-datasets
  * SOG-Bloomcast
* Squash-merged dependabot PR to update `fsspec` to 2026.6.0 re: server-side template injection vulnerability
  * MoaceanParcels
* Squash-merged dependabot PRs to update `jupyterlab` to 4.5.11 re: multiple vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
  * erddap-datasets


##### Miscellaneous

* started reviewing Alliance RPP application docs:
  * the minimums we exceed for resources are:
    * >81 compute vCPU-year; we need 128 for daily runs
    * >301 GB compute RAM; we need 480 for daily runs
    * additional resources for concurrent hindcast runs:
      * 112 vCPU-years
      * 420 GB RAM
  * *we could request a lot more storage*; the minimum for volumes, object storage, and shared file system
    is 11 TB each
  * our request size is "medium" based on vCPU-years and "small" based on storage
    * true regardless of whether we include hindcast runs or not
  * include names and ticket number(s) of staff consulted in application
  * RPP evaluation is different to RAC:
    * project justification: 50%
    * resource management and expertise: 50%



#### Thu 8-Oct-2026

Worked at ESB

Appt. w/ Dr. Moulson; see notes in Slack

##### SalishSeaCast

* `crop_gribs 12` stalled until ~10:24 waiting for 1 unprocessed file
* discovered that Pixi had somehow disappeared from 24.04 `nowcast0`
  * re-installed it


##### Miscellaneous

* missed Moad group mtg due to Moulson appt
  * Susan told me about Jose's discovery of `pygmt` library as alternative to `cartopy`
  * discussed `xarray` and `bottleneck` with Susan
    * need to understand "window means" and assess effects on means of slices
* explored the `bottleneck` issue in more detail:
  * primarily an issue when `Dataset.rolling()` or `Dataset.coarsen()` are used
  * also used in `Dataset.rank()` and `DataArray.rank()`
  * can be disabled by removal from environment or with `xarray.set_options(use_bottleneck=False)`
* UBC/DFO modeling collab mtg:
  * Susan re: Sacchi's obs and phytoplankton growth rate tuning
* Phys Ocgy seminar:
  * Anna Wünsche, Kiel University, "Human Impact on Salt Intrusion in the Partially Mixed Ems Estuary"


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * SalishSeaCast/docs


##### SalishSeaNowcast

* continued setup of `arbutus` instances using Ubuntu 26.04 and CephFS shared storage; PR#
  * researched run failures:
    * missing error messages is a bug in the OpenMPI stack:
      * https://github.com/open-mpi/ompi/issues/10389



#### Fri 9-Oct-2026

##### Miscellaneous

* Python 3.15 released
  * not available yet on conda-forge at 09:45
  * read What's New:
    * lazy imports
    * sentinel objects
    * frozendict
  * available from conda-forge at 13:00
* compiled list of places where I need to remove `bottleneck` from envs


##### SalishSeaNowcast

* continued setup of `arbutus` instances using Ubuntu 26.04 and CephFS shared storage; PR#
  * tried absolute path for `mpirun`
    * run failed on launch with `node-died` error
  * tried 1x15 decomposition with `land processor elimination` commented out
    * run failed on launch with `node-died` error
  * explored options for OpenMPI stack rollback to 4.1.6 or forward to 5.0.11; not easy
  * discussed with Susan and agreed to stick with 24.04 and volume storage for now
    * 26.04.1 was published in Aug-2026, after 26.04 image was released on `arbutus`
    * 26.04.2 is expected in Feb-2027


##### NEMO-4.2

* email to Michael about version he is using:
  * my plan:
    * NEMO 4.2.3 release from their GitLab
    * XIOS-2.5.x branch from their (presently down) GitLab



#### Sat 10-Oct-2026

Civic election advance poll

##### Miscellaneous

* continued prep for PoP OS clean install on `khawla`
  * conda environments:
    <!-- markdownlint-disable MD031 -->
    ```text
    2xrez-2017               /home/doug/conda_envs/2xrez-2017
    2xrez-202111             /home/doug/conda_envs/2xrez-202111
    FUN-dev                  /home/doug/conda_envs/FUN-dev
    SSAM-parse-tracks        /home/doug/conda_envs/SSAM-parse-tracks
    aims-workshop            /home/doug/conda_envs/aims-workshop
    bdytools                 /home/doug/conda_envs/bdytools
    cfgrib-grib_to_netcdf     /home/doug/conda_envs/cfgrib-grib_to_netcdf
    cookiecutter             /home/doug/conda_envs/cookiecutter
    dask-expts               /home/doug/conda_envs/dask-expts
    ecget                    /home/doug/conda_envs/ecget
    ecget-py313              /home/doug/conda_envs/ecget-py313
    erddap-datasets-dev      /home/doug/conda_envs/erddap-datasets-dev
    errdap-xarray            /home/doug/conda_envs/errdap-xarray
    fortls                   /home/doug/conda_envs/fortls
    moacean-parcels          /home/doug/conda_envs/moacean-parcels
    moad-pkgs-envs           /home/doug/conda_envs/moad-pkgs-envs
    mods-and-funcs           /home/doug/conda_envs/mods-and-funcs
    nbt2yaml                 /home/doug/conda_envs/nbt2yaml
    ncdump                   /home/doug/conda_envs/ncdump
    numeric-gh-pages         /home/doug/conda_envs/numeric-gh-pages
    numeric_2024             /home/doug/conda_envs/numeric_2024
    portfolio                /home/doug/conda_envs/portfolio
    puget-O2                 /home/doug/conda_envs/puget-O2
    pythonProject            /home/doug/conda_envs/pythonProject
    rpn-to-gemlam            /home/doug/conda_envs/rpn-to-gemlam
    salishsea-site           /home/doug/conda_envs/salishsea-site
    salishsea-tools          /home/doug/conda_envs/salishsea-tools
    sarracenia-env           /home/doug/conda_envs/sarracenia-env
    sss150                   /home/doug/conda_envs/sss150
    virtualizarr-docs        /home/doug/conda_envs/virtualizarr-docs
    virtualizarr-expts       /home/doug/conda_envs/virtualizarr-expts
    virtualizarr-tests       /home/doug/conda_envs/virtualizarr-tests
    vscode-default           /home/doug/conda_envs/vscode-default
    base                     /home/doug/miniforge-pypy3
                            /media/doug/warehouse/MEOPAR/analysis-doug/.pixi/envs/arbutus-2026-eval
                            /media/doug/warehouse/SalishSeaCast/NEMO-Cmd/.pixi/envs/dev
                            /media/doug/warehouse/SalishSeaCast/NEMO_Nowcast/.pixi/envs/dev
                            /media/doug/warehouse/SalishSeaCast/Reshapr/.pixi/envs/dev
                            /media/doug/warehouse/SalishSeaCast/SalishSeaCmd/.pixi/envs/dev
                            /media/doug/warehouse/SalishSeaCast/moad_tools/.pixi/envs/dev
    ```
    <!-- markdownlint-enable MD031 -->
  * confirmed that borgbackup passphrase is same as disk encryption
  * rsync-ed `~/Downloads/` to `warehouse/`
  * Vivaldi workspaces:
    * Mail & calendar
    * SalishSeaCast
    * arbutus.cloud
    * NEMO 4.2
    * Cycling
    * SalishSeaTools
    * ERDDAP
    * xarray Office hours
    * 2xrez-202111
    * Pixi & Marimo
    * wallabag
    * Minecraft
    * New Computers
    * Retirement
    * Plotly
    * France
    * MOAD Compute upgrade
    * Resilient-C
    * Home Fixes
  * backups to `lizzy` and `smelt`
  * clean install from ISO on flash drive
  * update packages:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo apt update
    sudo apt upgrade
    # reboot
    sudo apt update
    sudo apt autoremove
    ```
    <!-- markdownlint-enable MD031 -->
  * re-installed apps and packages:
    * `1password` via `.deb` package download
    * Vivaldi via `.deb` package download
    * VSCode via `.deb` package download
    * `borgbackup` via `apt`
    * `git` via PPA



#### Sun 11-Oct-2026

##### SalishSeaCast

* `crop_gribs 00` reported that it had timed out after 8 hours with 528 files unprocessed
  * investigation started at ~09:15:
    * `collect_weather 00 2.5km` and `crop_gribs 00` were still running
    * `nowcast.log` would not load in browser
    * `nowcast.log` file was bloated to ~1183416936 bytes
      * `tail` showed error messages from `gribapi`
  * recovery started at ~09:35:
    * killed `collect_weather 00 2.5km` and `crop_gribs 00`
    * `nowcast.log` stopped growing
    * realized that `fs.inotify` limits had reverted to low default values after last `skookum` reboot:
    * set new values:
      <!-- markdownlint-disable MD031 -->
      ```bash
        sudo sysctl fs.inotify.max_user_instances=2048
        sudo sysctl fs.inotify.max_user_watches=196608
        sudo sysctl -p
      ```
      <!-- markdownlint-enable MD031 -->
    * rotated logs so that website can show log file:
      <!-- markdownlint-disable MD031 -->
      ```bash
        # can't use `pixi run worker ...`
        pixi run python -m nemo_nowcast.workers.rotate_logs $NOWCAST_YAML
      ```
      <!-- markdownlint-enable MD031 -->
    * discovered only moved 00 file `/results/forcing/atmospheric/continental2.5/GRIB/20261011/00/001/20261011T00Z_MSC_HRDPS_APCP_Sfc_RLatLon0.0225_PT001H.grib2`
      that is way too large
      * moved it to `/tmp`
    * backfilling:
      <!-- markdownlint-disable MD031 -->
      ```bash
        pixi run worker collect_weather -- 00 2.5km --backfill --backfill-date 2026-10-11
        pixi run worker crop_gribs -- 00 --backfill
        # in another shell session:
        pkill -f collect_weather 06
        pixi run worker collect_weather -- 06 2.5km --backfill --backfill-date 2026-10-11
        pkill -f collect_weather 12
          # `crop_gribs 06` did its job, but didn't terminate
        # kill `crop_gribs 06`
        pixi run worker grib_to_netcdf -- forecast2
          # failed due to ~1 uncropped file
        pixi run worker crop_gribs -- 06 --backfill
          # success and triggered forecast2 automation
        # wait for forecast2 runs to finish
        pixi run worker collect_weather -- 12 2.5km --backfill --backfill-date 2026-10-11
      ```
      <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* continued restoration of `khawla` after clean install of `pop-os_24.04_amd64_nvidia_27.iso`
  * re-installed apps and packages:
    * `sshfs` via `apt`
    * `openjdk-21-jre-headless` via `apt` for Minecraft
    * `MultiMC` via `.deb` package download`
    * Pixi via `curl`
    * `bat`, `fd-find`, `ripgrep` `zizmor` via `pixi global install`
  * copied ed25519 keys from travel flash drive
  * cloned `dotfiles` repo into `~/`



### Week 42

#### Mon 12-Oct-2026

**Statutory Holiday** - Thanksgiving Day

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:25 due to 1 unprocessed file


##### Miscellaneous

* continued restoration of `khawla` after clean install of `pop-os_24.04_amd64_nvidia_27.iso`
  * enabled 1Password extension integration in Vivaldi by uncommenting `vivaldi-bin` in
    `/etc/1password/custom_allowed_browsers`
  * cloned `borg-bkup` repo into `~/`
  * created `~/.borg-passphrase`
  * created `~/.ssh/config` with `lizzy` host so that I can mount the backup
    <!-- markdownlint-disable MD031 -->
    ```text
    ln -s ~/dotfiles/pop_os/khawla/.ssh/config ~/.ssh/config
    ln -s ~/dotfiles/pop_os/khawla/.gitconfig ~/.gitconfig
    ln -sf ~/dotfiles/pop_os/khawla/.bash_aliases ~/.bash_aliases
    ln -sf ~/dotfiles/pop_os/khawla/.cookiecutterrc ~/.cookiecutterrc
    ```
    <!-- markdownlint-enable MD031 -->
  * extracted trees from borg backup on lizzy:
    * note that borg extracts tree to current directory with its full path prefix; e.g.
      `home/doug/Desktop/`; need to extract then move
    * `Desktop/`
    * `Documents/`
  * re-installed apps and packages:
    * `gnucash` via `Flatpak`
      * need to find preferences to get UI layout back
    * `Slack` via `Flatpak`
    * Jetbrains Toolbox via tarball download
    * PyCharm via Jetbrains Toolbox
  * set up VSCode:
    * Default profile extensions:
      * Remote SSH
      * Code Spell checker
        * Canadian English Dictionary
      * Clipboard
      * GitLens
    * Markdown profile extensions:
      * duplicate Default
      * Emoji
      * Markdown All in One
      * markdownlint
    * Python profile extensions:
      * duplicate Default
      * Python
      * Pixi Code
      * Even Better TOML
    * reStructuredText profile extensions:
      * duplicate Python
      * reStructuredText
      * reStructuredText Syntax highlighting
      * Extension Pack for reStructuredText
    * copied default `settings.json` and `keybindings.json` from backup
      * learned how settings and key bindings are handled in the profiles settings
    * added `literal-block` code snippet to Markdown profile
* restored YubiKey set up as alternative unlock mechanism on `khawla` for auth with 1password ssh agent
  * refs:
    * Wed 22-Jul-2026 notes on setup for `khawla`
    * ref https://support.system76.com/articles/yubikey-login/
      <!-- markdownlint-disable MD031 -->
      ```bash
      # open spare root terminal in case I need to revert things
      sudo su
      # in regular terminal
      sudo apt install -y libpam-yubico yubikey-personalization yubikey-manager
      # store previously generated challenge file from YubiKey slot 2
      sudo mkdir /var/yubico
      sudo chown root /var/yubico
      sudo chmod 700 /var/yubico
      ykpamcfg -2 -v
      sudo mv ~/.yubico/challenge-<SERIAL> /var/yubico/$USER-<SERIAL>
      sudo chown root:root /var/yubico/$USER-<SERIAL>
      sudo chmod 600 /var/yubico/$USER-<SERIAL>
      # enable YubiKey authentication
      sudo dpkg-reconfigure libpam-yubico
      # in the 1st panel, set parameters (debugging enabled) for Yubico PAM to:
      mode=challenge-response debug chalresp_path=/var/yubico
      # in the 2nd panel, add Yubico authentication with YubiKey to the list of enabled profiles
      # that dpkg-reconfigure results in a line added to /etc/pam.d/common-auth
        auth required pam_yubico.so mode=challenge-response chalresp_path=/var/yubico
      # delete that line
      # copy polkit-1 config
      sudo cp /usr/lib/pam.d/polkit-1 /etc/pam.d/polkit-1
      # add PAM config to enable YubiKey as sufficient authentication
      sudo nano /etc/pam.d/yubico-sufficient
      auth sufficient pam_yubico.so mode=challenge-response chalresp_path=/var/yubico
      # set YubiKey as sufficient auth for polkit-1
      sudo nano /etc/pam.d/polkit-1
      @include yubico-sufficient  # above @include common-auth
      ```
      <!-- markdownlint-enable MD031 -->
* set up MultiMC
  * restored `home/doug/.local/share/multimc/instances/` from backup
  * no option to launch on nvidia GPU like there was before clean install
* improved notification display time by restoring files in
  `.config/cosmic/com.system76.CosmicNotifications/v1/`
  from backup
  * ref: https://github.com/pop-os/cosmic-notifications/issues/138


  * TODO:
    * drop `~/dotfiles/pop_os/khawla/.profile`
    * drop `~/dotfiles/pop_os/khawla/githooks`
    * drop rustup setup from `~/.bash_aliases`
    * drop `ln-post-commit` from `~/.bash_aliases`
    * drop `ttitle()` from `~/.bash_aliases`


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * AtlantisCmd



#### Tue 13-Oct-2026

##### Dependency Updates

* Squash-merged `pre-commit` auto-update PRs re: `black` 26.10.1 re: GHA security issue
  * NEMO_Nowcast
  * erddap-datasets
  * NEMO-Cmd
  * SalishSeaCmd
  * SOG-Bloomcast-Ensemble
  * salishsea-site
  * MoaceanParcels
  * cookiecutter-MOAD-pypkg
  * gha-workflows
  * SalishSeaTools
  * SalishSeaNowcast
  * Reshapr
  * moad_tools
  * AtlantisCmd
* Squash-merged `dependabot` PR to update `virtualenv` to 21.7.13 re: multiple vulnerabilities
  * gha-workflows
* Squash-merged `dependabot` PR to update `tornado` to 6.5.9 re: multiple vulnerabilities
  * ECget


##### Miscellaneous

* started work on Alliance RPP application for `arbutus`:
  * Google doc shared with Susan



#### Wed 14-Oct-2026

##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:
  * watched run to collect memory footprint info:
    * NEMO nowcast-green running:
      * `nowcast0`: ~30% of 60G RAM
      * `nowcast1`: ~25% of 60G RAM
    * `nowcast0` RAM spiked to ~60% during wwatch3 prep
    * `wwatch1`: ~12% of 60G RAM during wwatch3-nowcast run
  * searched email and Slack and found that the last time I updated the list of downstream users was
    20-Dec-2024
    * additions in approximately reverse chrono order:
      * Loius Djate, Dalhousie (unconfirmed)
      * CIOOS Pacific
      * Hal Bradbury
      * Brian Hunt
      * Northwest Association of Networked Ocean Observing Systems (NANOOS)
* used `Disks` utility on `khawla` and https://system76.com/support/extra-drive/ to mount `warehouse` drive at startup time


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `setup-pixi` to 0.11.1 re: feature & dependency updates
  * moad_tools
  * gha-workflows
  * AtlantisCmd
* Squash-merged `update-pixi-lockfile` PR:
  * Reshapr



#### Thu 15-Oct-2026

Worked at UBC while Rita was at home

##### SalishSeaCast

* `download_live_ocean` timed out at 11:37
  * email from Kate saying that run was delayed by data centre shutdown
  * persisted 14oct26 extraction file
  * manually ran `make_live_ocean_files` at ~11:50 to restart automation

  * try to collect today's extraction later in the afternoon so that we have boundary conditions for hindcasts


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * NEMO_Nowcast


##### Miscellaneous

* home alarm system was malfunctioning when we woke up
  * could not disable perimeter armed state from app; was able to do so via code on panel
  * panel reports communications failure
    * beeping twice every 10 seconds until I left it in the coms failure report
  * spent 30 minutes on hold waiting for tech support
  * issue was resolved when I got home
    * log suggests that issue may have resolved while I was on hold waiting for tech support
* continued work on Alliance RPP application for `arbutus`:
  * sent Slack message to Venkat ans Michael asking for a meeting next week to discuss RPP
  * run time for `nowcast-green` from log for hindcast estimates:
    * launch `make_forcing_links`: 08:54:56
    * `watch_NEMO` says "run completed": 09:20:03
    * elapsed time: 25m7s
      * use 30m per model day for estimates
        * 48 model days per calendar day
        * 7d15h per model year
        * 2000 (start of spin-up) to end of 2027 (pessimistic catch-up to real-time) = 28 model years
          * 213 calendar days (just over 7 months)
  * storage for `nowcast-green` results for hindcast estimates:
    * 30 model days consumed 170G
      * use 5.7G per model day for estimates
        * hindcast storage is a little less due to less frequent restart files
          * restart files are 793M per model day
      * 30 days of hindcast results would take our volume storage to 81% used



#### Fri 16-Oct-2026

##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * gha-workflows


##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:
  * discussed questions from yesterday's analysis with Susan:
    * 7 years of spin-up?: fine
    * re-do factor: ~30% to get us to 9+ months
    * does she plan to do tuning on `arbutus` or `trillium`?: not `arbutus`
    * how much hindcast storage do we need on `arbutus`?: 500G
    * question for ARC: should we target HPC or cloud for hindcast?
  * resource request summary:
    * automation:
      * 1 head node
      * 7 compute nodes
      * 2 spare/testing nodes
    * hindcast:
      * 7 compute nodes
* IOS seminar:
  * Cathryn Murray, “Investigating the Hidden Depths of the Environmental Impacts of Commercial Shipping”
    * provides funds for Cassidy/Raisha/Susan scrubber water work



#### Sat 17-Oct-2026

##### Miscellaneous

* Polyglot Unconference:
  * Session 1:
    * How do we teach and assess knowledge in the age of AI?
  * Session 2:
    * Our bronze age is collapsing; anti-patterns of agentic engineering
      * agent code will work; don't worry about it
  * lunch
    * conversation with Fateme
  * Session 3:
    * Shipping code is a coping mechanism
      * `herdr`: alternative to tmux that groks agent sessions
  * Session 4:
    * Docs, skills & guardrails (In-repo agent instructions)
      * `AGENTS.md`, `skills.md`
      * architect decision records (ADRs)
  * Session 5:
    * Local AI vs Cloud AI discussion
      * LMstudio and unsloth for local
      * need beefy hardware or reduced expectations
      * get on with the rest of your life while the agents work
  * Session 6:
    * How do we keep having fun in the age of annoying agents?
      * agent code will work; don't worry about it
      * get on with the rest of your life while the agents work


##### SalishSeaCast

* uptimerobot started reporting website and ERDDAP down last night
  * ERDDAP bounced a couple of times
  * everything recovered just after 11:00
    * `crop_gribs 06` failed with 528 unprocessed files
    * `collect_weather 06 2.5km` got 0 files
  * recovery started at ~18:17:
    * killed `collect_weather 06 2.5km`
    * backfilling:
      <!-- markdownlint-disable MD031 -->
      ```bash
        pixi run worker crop_gribs -- 06 &
        pixi run worker download_weather -- 06 2.5km --backfill
        # wait for forecast2 runs to finish
        pixi run worker crop_gribs -- 12 &
        pixi run worker download_weather -- 12 2.5km --backfill
        pixi run worker crop_gribs -- 18 &
        pixi run worker collect_weather -- 18 2.5km --backfill --backfill-date 2026-10-17
      ```
      <!-- markdownlint-enable MD031 -->



#### Sun 18-Oct-2026

Max & Jingli arrived

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:24 due to 1 unprocessed file
* found lots of unfinished workers from last nights backfilling:
  * `make_plots nemo forecast2 publish --run-date 2026-10-16`
  * `make_plots nemo nowcast research --run-date 2026-10-17`
  * `make_plots nemo nowcast comparison --run-date 2026-10-16`
  * `make_plots nemo forecast publish --run-date 2026-10-17`
  * `make_plots nemo nowcast-green research --run-date 2026-10-17`
  * `make_averaged_dataset day physics --run-date 2026-10-17`
  * `make_averaged_dataset day biology --run-date 2026-10-17`
  * `make_averaged_dataset day chemistry --run-date 2026-10-17`
  * `crop_gribs 12`
  * `make_plots nemo forecast2 publish --run-date 2026-10-17`
  * `collect_weather 18 2.5km`
  * `crop_gribs 18`
  * killed `make_plots` workers
  * killed `make_averaged_dataset` workers
* manually re-ran `make_averaged_dataset` workers:
  * saw version mismatch warnings
  * can't connect to `salish`
    * opened helpdesk ticket
      * Henryk rebooted `skookum` on 19oct at ~09:15; `/home` was stalled due to data centre router issue



### Week 43

#### Mon 19-Oct-2026

Max & Jingli visiting

##### SalishSeaCast

* started `dask` cluster on `salish` in a new `tmux` session
* automation froze at ~08:53
  * `nowcast/19oct26` run at 50.3%
  * website failing with 502 proxy error
  * opened helpdesk ticket re: `skookum`
    * Henryk rebooted `skookum` at 13:36:
      * `/home` was stalled due to data centre router issue
      * mounts from `salish` were stale
* recovery started at ~14:35:
    <!-- markdownlint-disable MD031 -->
    ```bash
      # set necessary higher limits for file system inotify instances and watches:
      sudo sysctl fs.inotify.max_user_instances=2048
      sudo sysctl fs.inotify.max_user_watches=196608
      sudo sysctl -p
      # start SalishSeaNowcast components
      cd /SalishSeaCast/SalishSeaNowcast
      source .env
      pixi run supervisord --configuration $NOWCAST_CONFIG/supervisord.ini
      # start ERDDAP
      sudo su - tomcat
      /opt/apache-tomcat-10.1.40/bin/startup.sh
      exit
      # start website
      pushd /SalishSeaCast/salishsea-site
      mamba activate /SalishSeaCast/salishsea-site-env
      supervisord -c /SalishSeaCast/salishsea-site/supervisord-prod.ini
      mamba deactivate
      popd
      # restart automation
      source .env
      pixi run worker make_forcing_links -- arbutus ssh  # start forecast/19oct26 run
      pixi run worker download_results -- arbutus nowcast
      pixi run worker crop_gribs -- 18 &
      pixi run worker collect_weather -- 18 2.5km --backfill --backfill-date 2026-10-19
      # backfilled day-averaged datasets
      pixi run worker make_averaged_dataset -- day physics --run-date 2026-10-17
      pixi run worker make_averaged_dataset -- day chemistry --run-date 2026-10-17
      pixi run worker make_averaged_dataset -- day biology --run-date 2026-10-17
      pixi run worker make_averaged_dataset -- day physics --run-date 2026-10-18
      pixi run worker make_averaged_dataset -- day chemistry --run-date 2026-10-18
      pixi run worker make_averaged_dataset -- day biology --run-date 2026-10-18
    ```
    <!-- markdownlint-enable MD031 -->


##### Reshapr

* dropped `bottleneck` as a dependency because it can lead to numerical instabilities in
  rolling window statistics and is no longer maintained; PR#225
  * `xarray=2026.09.0` disables it by default to prefer correctness over performance



#### Tue 20-Oct-2026

Max & Jingli left

##### SalishSeaCast

* `crop_gribs 00` timed out at ~23:15 with 11 files unprocessed:
  * `collect_weather 00 2.5km` finished after `crop_gribs 00` timed out
    * ran `crop_gribs 00 --backfill --debug`
    * found and cleaned up uncropped files using `fd`
* `download_live_ocean` was delayed until ~10:21
* `crop_gribs 12` was delayed until ~10:25 due to 1 unprocessed file


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `setup-pixi` to 0.11.2 re: bug fix & docs updates
  * moad_tools
  * AtlantisCmd
  * gha-workflows


##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:



#### Wed 21-Oct-2026

##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:
  * posted work-in-progress docs to ARC ticket for tomorrow's mtg

##### `arbutus.cloud`

* updated and rebooted all VMs re: eMudhra intermediate CA compromise incident
* updated Pixi on `nowcast0`


##### Dependency Updates

* Squash-merged dependabot PR to update `mako` to 1.4.2 re: path traversal vulnerability
  * SOG-Bloomcast
* Start updates of our repos re: eMudhra intermediate CA compromise incident:
  * `pixi update pip certifi ca-certificates`
  * Reshapr - done in PR#226



#### Thu 22-Oct-2026

Worked at ESB

##### Miscellaneous

* zoom mtg w/ Susan, Kellen & Michael of ARC re: Alliance RPP application for `arbutus`:
  * questions for ARC:
    * should we request 7 x 16 core cloud instances or HPC allocation for hindcast
      * at default/RAC priority estimated calendar time is the same
        * HPC could be 3x faster if we had high enough priority
        * cloud enables us to run continuously
      * request cloud
        * *add to proposal that our use and documentation of cloud is a benefit to Community*
          *of other users who might run NEMO on cloud*
    * how should we complete sections 4.2 & 4.3?
      * are they all N/A with all details going in 4.4 if we are 100% cloud?
      * *complete the sections because that's what reviewers expect*
        * *stretch the questions as necessary*
    * pros/cons of volume vs. shared (CephFS) storage
      * *CephFS may be more performant*
        * *what we are doing is okay*
        * *request CephFS storage if we plan to play with it*
    * should I be using volume-backed instances?
      * am I understanding the value/utility of volume-backed instance correctly?
        * *yes, my understanding is correct*
        * *our use of volume storage and stored images for reboots is an adequate alternative to*
          *volume-backed instances*
        * *storage for volume-backing has to be included in volume ask*
  * other notes from meeting:
    * add discussion of MPI workload and reason for on-demand commute need to section 1
    * add sharing of running NEMO in the cloud to section 1 as community benefit that we provide
    * double or more our volume storage ask
    * add CephFS storage ask
    * complete section 4
    * add justification of compute rather than persistent VMs
      * 100% compute use means that workload doesn't tolerate CPU over-subscriptions
    * add justification for bypassing 30d walltime limit on hindcast VMs because of 100% compute use
    * add discussion of intent to investigate stop/start of daily-run compute VMs
* MOAD group mtg; see whiteboard
* Phys Ocgy seminar:
  * Flood modeling for Surrey
* started using PyCarm on `khawla` after clean install of `pop-os_24.04_amd64_nvidia_27.iso`:
  * had to install `Miniforge3` to get `conda` and `mamba` and so that there is a `~/.conda/environments.txt`
    for the PyCharm environment manager to use
    <!-- markdownlint-disable MD031 -->
    ```bash
    curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"

    conda config --set auto_activate_base false
    mamba install --name base --override-channels --channel conda-forge mamba libmamba "ca-certificates>=2026.10.19"
    ```
    <!-- markdownlint-enable MD031 -->


##### Dependency Updates

* Continued updates of our repos re: eMudhra intermediate CA compromise incident:
  * `pixi update pip certifi ca-certificates`
  * NEMO-Cmd - done in PR#177
  * MOAD/docs - done in PR#95
  * SalishSeaCast/docs - done in PR#102



#### Fri 23-Oct-2026

##### SalishSeaCast

* `collect_weather 12 2.5km` was delayed until 09:40


##### Dependency Updates

* Update dependencies in `NEMO-Cmd` from `update-pixi-lockfile` PR that got out of sync; PR#178:
  * `gitpython`, `hatch`, `pillow`
* Squash-merged `update-pixi-lockfile` PR:
  * SalishSeaCmd
* Continued updates of our repos re: eMudhra intermediate CA compromise incident:
  * `pixi update pip certifi ca-certificates`
  * NEMO-Cmd - done in PR#177
  * MOAD/docs - done in PR#95
  * SalishSeaCast/docs - done in PR#102
  * SalishSeaCmd - done in PR#170
  * AtlantisCmd - done in PR#156
  * gha-workflows - done in PR#125
  * NEMO_Nowcast - done in PR#118
  * moad_tools - done in PR#165
  * PythonNotes - done in PR#6
* Updated SalishSeaCmd on host where I have it installed:
  * `nibi`
  * `fir`
  * `trillium`
  * `rorqual`
  * `arbutus`
  * `narval`
    * included migration from `mamba` to Pixi


##### Miscellaneous

* updated #moad-python-notes post re: eMudhra mitigation with instructions for `conda` envs
* got Gemini to create an `AGENTS.md` template for PyCharm's AI Assistant about the use of pixi
  * see "Agentic Dev & PyCharm" notebook



#### Sat 24-Oct-2026

##### SOG-Bloomcast-Ensemble

* experimented with `AGENTS.md` file
  * it successfully steered Junie to use Pixi
  * it needs to be tuned to discourage running tests in all possible environments


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * SOG-Bloomcast-Ensemble
* Continued updates of our repos re: eMudhra intermediate CA compromise incident:
  * `pixi update pip certifi ca-certificates`
  * SOG-Bloomcast-Ensemble - done in PR#152
  * SalishSeaTools - done in PR#232
  * MoaceanParcels - done in PR#135
  * cookiecutter-MOAD-pypkg - done in PR#81
  * SOG-Bloomcast - done in PR#62
  * SalishSeaNowcast - done in PR#510
  * erddap-datasets - done in PR#115
* Squash-merged dependabot PRs to update `pillow` to 13.0.0 re: removals, deprecations, docs & multiple vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
  * SOG-Bloomcast
* Squash-merged dependabot PRs to update `virtualenv` to 21.14.13 re: multiple vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
  * gha-workflows
  * FUN
  * salishsea-site
  * SOG
* Squash-merged dependabot PRs to update `filelock` to 4.2.1 re: multiple vulnerabilities
  * SalishSeaTools
  * MoaceanParcels
  * gha-workflows
  * salishsea-site
  * FUN
* Squash-merged dependabot PRs to update `brotli` to 1.2.1 re: remote code execution vulnerability
  * SalishSeaTools
  * SOG-Bloomcast
  * MoaceanParcels
  * salishsea-site
  * FUN
* Squash-merged dependabot PRs to update `nbconvert` to 7.17.2 re: arbitrary file write vulnerability
  * SalishSeaTools
  * MoaceanParcels
* Squash-merged dependabot PRs to update `setuptools` to 84.1.0 re: Windows path escape vulnerability
  * SOG-Bloomcast
  * gha-workflows
  * salishsea-site
  * FUN


##### Miscellaneous

* uninstalled `Miniforge3-pypy` from `ocean`



#### Sun 25-Oct-2026

##### Miscellaneous

* installed Miniforge3 to get latest `mamba`, `conda` and updates re: eMudhra intermediate CA certs issue
* updated `update-pixi-lockfile` workflows to all happen early in the morning on the 4th of the month
  instead of on the same day as `sphinx-linkcheck` so that I have a set day for updates
  * gha-workflows
  * NEMO_Nowcast
  * AtlantisCmd
  * Reshapr
  * moad_tools
  * MOAD/docs
  * SalishSeaNowcast
  * NEMO-Cmd
  * SalishSeaCmd
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs


##### erddap-datasets

* removed `bottleneck` re: possible numerical instability; PR#116
  * updated env on `skookum`


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PR:
  * SOG-Bloomcast-Ensemble
* Continued updates of our repos re: eMudhra intermediate CA compromise incident:
  * `pixi update pip certifi ca-certificates`
  * ECget - did deployment not repo; see notes below
  * salishsea-site - done in PR#191
  * analysis-doug - done in PR#84
  * FUN - done in PR#51
* Squash-merged dependabot PRs to update `black` to 26.10.1 re: remote code execution vulnerability
  * gha-workflows
  * salishsea-site
  * MoaceanParcels
  * SalishSeaTools
  * cookiecutter-MOAD-pypkg
  * FUN


##### gha-workflows

* dropped `requirements.txt` and its update task to stop the noise from dependabot; PR#131
* added assignment to me and `dependencies` label to pixi lockfile update PRs to try to resolve
  lack of notification issue; PR#132


##### ECget

* updated `pip`, `certifi`, and `ca-certificates` in deployment on `ocean` in `/data/dlatorne/SOG-projects/ECget/`:
  <!-- markdownlint-disable MD031 -->
  ```bash
  mamba activate ecget
  mamba install --name my-env --override-channels --channel conda-forge "pip=26.2.2"
  mamba install --name my-env --override-channels --channel conda-forge "certifi>=2026.10.19"
  mamba install --name my-env --override-channels --channel conda-forge "ca-certificates>=2026.10.19"
  ```
  <!-- markdownlint-enable MD031 -->
* repo needs **so much** love; Python version in env YAML file in 3.6 😱


##### cookiecutter-analysis-repo

* removed `bottleneck` re: possible numerical instability; PR#51


##### SalishSeaTools

* removed `bottleneck` re: possible numerical instability; PR#234


##### SalishSeaNowcast

* removed `bottleneck` re: possible numerical instability; PR#512
  * updated env on `skookum`
  * updated env on `arbutus`


##### PythonNotes

* removed `bottleneck` re: possible numerical instability; PR#7


##### analysis-doug

* removed `bottleneck` re: possible numerical instability; PR#85


##### MoaceanParcels

* removed `bottleneck` re: possible numerical instability; PR#137



### Week 44

#### Mon 26-Oct-2026

##### SalishSeaNowcast

* updated broken NFS setup docs link in `arbutus` deployment docs; PR#513


##### NEMO-Cmd

* test Python 3.15:
  <!-- markdownlint-disable MD031 -->
  ```bash
  pixi add --feature py315 python=3.15
  pixi workspace environment add test-py315 --feature py315 --feature test
  ```
  <!-- markdownlint-enable MD031 -->
  * test suite runs cleanly


##### Miscellaneous

* used `pixi global install mercurial` to install `hg` on `khawla` to that `NEMO-Cmd` test suite runs cleanly



#### Tue 27-Oct-2026

##### SalishSeaCast

* Fraser River turbidity data stream stopped


##### NEMO-Cmd

* released v26.2 prior to update to Python 3.15



#### Wed 28-Oct-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:28 due to 1 unprocessed file
* `make_turbidity_file` failed due to insufficient data

##### Dependency Updates

* Squash-merged dependabot PR to update `urllib3` to 2.8.0 re: infinite loop vulnerability
  * cookiecutter-djl-pypkg
* Squash-merged dependabot PR to update `nbconvert` to 7.17.2 re: arbitrary file write vulnerability
  * ECget
* Squash-merged dependabot PR to update `certifi` to 2026.10.19 re: eMudhra intermediate CA certs vulnerability
  * cookiecutter-djl-pypkg
* Squash-merged dependabot PRs to update `black` to 26.10.1 re: remote code execution vulnerability
  * FUN
* Squash-merged dependabot PRs to update `virtualenv` to 21.14.13 re: multiple vulnerabilities
  * SOG-forcing


##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:
  * wrote Resource Request Justification section (4)
  * added prompts from ARC consultation notes for other bits to be added/finished



#### Thu 29-Oct-2026

Worked at ESB while Rita is at home

##### Miscellaneous

* MOAD group mtg; see whiteboard
* continued work on Alliance RPP application for `arbutus`:
  * addressed Susan's comments
  * worked on polishing Susan's re-org (new copy of doc) of section 4
* Phys Ocgy seminar:
  * Andrea van Langen Rosón, Flanders Marine Institute and Ghent University PhD student
  * "Resolving coastal CO₂ dynamics in the North Sea at unprecedented resolution combining
    satellite ocean colour and machine learning approaches."



#### Fri 30-Oct-2026

##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:
  * added paragraph that addresses the planned 30d walltime limit on `arbutus` VMs
  * polished doc with Susan
* buffed `ocean` ssh config:
  * dropped `old-arbutus.cloud`
  * added connection multiplexing for all hosts instead of just uncommitted test for `arbutus`
* added `lf` alias to `.bashrc` on `ocean`
* AAPS AGM on Zoom


##### `arbutus` Migration

* created image snapshot of head node named `head-cb16-60gb-560-01jul26`



#### Sat 31-Oct-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:25 due to 1 unprocessed file


##### Miscellaneous

* updated PyCharm on `khawla` to 2026.2.4 re: eMudhra CA certs issue
* continued work on Alliance RPP application for `arbutus`:
  * reviewed Susan's narrative CV



## November

<!-- markdownlint-disable MD001 -->
#### Sun 1-Nov-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:27 due to 1 unprocessed file
* `make_turbidity_file` failed due to insufficient data


##### Miscellaneous

* continued work on Alliance RPP application for `arbutus`:
  * final read-through of proposal



### Week 45

#### Mon 2-Nov-2026

##### SalishSeaCast

* `watch_NEMO` progress messages aren't appearing in log
  * restarted `log_aggregator` on `skookum` at ~11:30
* `make_turbidity_file` failed due to insufficient data
  * Fraser River buoy site time stamps looks like they rolled back 1h despite no time change


##### Miscellaneous

* NEMO monthly seminar:
  * Natasha Ridenour: CoP GitHub org/page is coming into existence
    * starting with issues
  * Michael Dunphy: Hourly runoff forcing for the Pacific coast of Canada
    * Maxim, James Craig
    * ~7200 watersheds into CIOPS-West domain
    * HRDLPS operational since 1may25
    * RAVEN hydrological model framework, James Craig, Waterloo
    * calibrated against 219 gauges
  * Tahya Weiss-Gibbons: The Role of the North Pacific on Arctic Ocean Freshwater Pathways
    * Clark Penelly, Paul G. Myers
* finished work on Alliance RPP application for `arbutus`:
  * Susan submitted the application


##### SalishSeaTools

* dug into Camryn's issue with a `ValueError` due to array dimensions size mismatch in
  `visualizations.contour_thalweg()`
  * `contour_thalweg()` is written to use `netCDF4.Dataset` objects and the compatibility of those
    with `xarray.DataArray` objects appears to have broken
    * TODO: refactor `visualizations` module to use `xarray` objects and more explicit casts to `numpy` arrays



#### Tue 3-Nov-2026

##### SalishSeaCast

* `watch_NEMO` progress messages are working now
* `make_turbidity_file` failed due to insufficient data
  * checked `/results/observations/ECCC/fraser_buoy.csv` and found 24 lines for 2nov26, but timezone
    column contains `MST`
    * suspect that `MST` is messing up date/time processing in `make_turbidity_file`
    * stepped through code in debugger and found that `MST` isn't the issue
    * code worked when I stepped through it at ~10:00 but it had failed at 08:28:24
      * issue appears to be a hardcoded requirement for >19 rows in the selected dataframe in
        `make_turbidity_file._calcAvgT()`
        * I don't fully understand how/why that is impacted by the 1nov26 time non-change; discussed
          it with Susan and agreed to try changing the condition to >18 instead of debugging
          * hacked that change on `skookum` to test tomorrow
* dug into `WARNING [make_plots] findfont: Failed to find font weight medium for Bitstream Vera Sans, now using 400.` messages
  * changing `weight="medium"` to `weight="normal"` in `nowcast.figures.website_theme` quiets the warnings
  * DejaVu fonts are an extended successor to Bitstream Vera
  * visual comparison of DejaVu to Bitstream Vera figures show no difference to my eye



#### Wed 4-Nov-2026

##### Dependency Updates

* 11 out of 11 `update-pixi-lockfile` actions were assigned to me because I added explicit assignment
  to the reusable workflow
  * 11 out of 11 `update-pixi-lockfile` actions produced GitHub notifications
  * 10 out of 11 `update-pixi-lockfile` actions produced email notifications:
    * exception: NEMO_Nowcast
  * 11 out of 11 PRs still require manual release of 2 workflows, but 1 is the (redundant) assignment workflow


##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:35 due to 1 unprocessed file
* confirmed that `make_turbidity_file` worked correctly
* `grib_to_netcdf nowcast+` failed due to missing `00/001/` file
  * no cropped files!
  * `crop_gribs 00 2.5km` failed due to directory creation race conditions
  * recovery started at ~10:45:
    <!-- markdownlint-disable MD031 -->
    ```bash
    crop_gribs 00 --backfill --debug
    grib_to_netcdf nowcast+
    upload_forcing arbutus nowcast+
    upload_forcing robot.nibi nowcast+
    upload_forcing optimum-hindcast nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
* confirmed that all but 1 font weight warnings are gone
  * found 3 hard-coded `Bitstream Vera Sans` instances:
    * `notebooks/DevelopingSalinityTemplate.ipynb`
    * `nowcast.figures.research_ferries`
    * `nowcast.figures.research_VENUS`


##### Miscellaneous

* listened to SHARCNET webinar "Introduction to Git 2026: Version Control in Modern Software Development"
  * Speaker: Ed Armstrong
  * a little ragged toward the end
  * definitely doesn't deliver on the abstract promise of using Git with agentic AI
  * TODO: look for video as training resource for MOAD
* installed Air plug-in in PyCharm on `khawla`


##### SalishSeaNowcast

* added `AGENTS.md`; PR#515
  * copied edited example from Gemini in `SOG-Bloomcast-Ensemble` and edited it for `SalishSeaNowcast`
  * used Junie CLI in and Air session to review and improve it
* changed turbidity data hours threshold in `make_turbidity_file._calcAvgT()` from 19 to 18; PR#516
  * it seems to be tightly coupled with the time at which the worker runs. It failed in production
    when run at 08:28:24 on 3nov26 but worked when run in the debugger at ~10:00.
  * used Junie to do most of the work including adding unit tests for `_calcAvgT()`
* add `gh` to dev env for Junie to use; PR#517
* started changing font specs for all figures; PR#518
  * weight from `medium` to `normal` in 4 modules to silence warnings about unavailable weight value of 500



#### Thu 5-Nov-2026

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:35 due to 2 unprocessed files
* `download_live_ocean` was timed out at 11:28
  * email from Kate at ~11:00 that delay was due to issue with the atmosphere model;
    expected resolution by 13:30
  * re-ran manually at 11:42
  * update from Kate that things were still bad at 13:35
  * `crop_gribs 18` went into a death loop due to a corrupted GRIB message at 14:23
    * killed at ~16:00
  * `manager` crashed and restarted at 15:15
  * started recovery at ~18:30:
    * `crop_gribs 18` refused to launch without `bottleneck` in the env
    * killed `collect_weather 18 2.5km`
    * `download_live_ocean`; `make_live_ocean_files` didn't get launched
    * `pixi run -m nemo_nowcast.workers.rotate_logs $NOWCAST_YAML`
    * `make_live_ocean_files` refused to launch without `bottleneck` in the env
    * `pixi add bottleneck`
    * `make_live_ocean_files` got automation started
    * `collect_weather 00 2.5km`
    * `crop_gribs 00 2026-11-06`
    * `download_weather 00 1km` failed due to no files
    * `download_weather 12 1km`
* discovered that `sarracenia` has been collecting WEonG APCP files since 27oct


##### SalishSeaNowcast

* finished changing font specs for all figures; PR#518
  * replace outdated `Bitstream Vera Sans` family with updated `DejaVu Sans`
* updated `AGENTS.md` re: `origin` on GitHub and `gh` in dev env to reduce repetitions discovery
  work by agents; PR#519
* deployed changes to `skookum`


##### Miscellaneous

* lunch with Paul Covert
* UBC-IOS modeling mtg:
  * Michael Dunphy, Hunting for Bugs in NEMO with LLMs
  * started with ChatGPT 5.6
  * ocean.ographer.ca/aibugs
  * using apptainer for contain agent
  * OpenCode harness with Mistral and Cortecs
  * 200k seems ot be the sweet-spot for max context size
  * why commit-message skill rather than in AGENTS.md?
    * just an example to show the skill concept
* Phys Ocgy seminar:
  * Rich's Arctic Adventure



#### Fri 6-Nov-2026

##### SalishSeaCast

* `collect_weather 00 2.5km` and `crop_gribs 00` stopped with 319 unmoved/unprocessed files
  * perhaps due to them running backgrounded in a terminal session that I killed?
  * no subsequent automation
  * recovery started at ~09:00:
    * `collect_weather 00 2.5km` failed repeatedly with "Invalid cross-device link" errors on files
      that had already been processed
      * moved processed files aside and did fresh download
    <!-- markdownlint-disable MD031 -->
    ```bash
    mv /results/forcing/atmospheric/continental2.5/GRIB/20261106/00/ \
       /results/forcing/atmospheric/continental2.5/GRIB/20261106/00.aside
    # --debug to avoid launching 06 workers
    crop_gribs 00 --debug  # in a separate terminal session to isolate eccodes barf
    download_weather 00 2.5km --backfill --debug
    crop_gribs 06  # in a separate terminal session to isolate eccodes barf
    collect_weather 06 2.5km --backfill --backfill-date 2026-11-06
    # wait for forecast2 runs to finish
    pkill -f collect_weather  # worker started after collect_weather 06
    collect_weather 12 2.5km --backfill --backfill-date 2026-11-06
    ```
    <!-- markdownlint-enable MD031 -->
  * `grib_to_netcdf nowcast+` failed due to missing `20261105T18Z_MSC_HRDPS_UGRD_AGL-10m_RLatLon0.0225_PT005H_SSC.grib2`
    * realized that I never ran `crop_gribs 18` last night after the trouble getting `bottleneck` re-installed
      * recovery:
        <!-- markdownlint-disable MD031 -->
        ```bash
        crop_gribs 18 --backfill --fcst-date 2026-11-05 --debug
        grib_to_netcdf nowcast+
        upload_forcing arbutus nowcast+
        upload_forcing optimum nowcast+
        upload_forcing robot.nibi nowcast+
        ```
        <!-- markdownlint-enable MD031 -->


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * moad_tools
  * gha-workflows
  * NEMO_Nowcast
  * AtlantisCmd
  * MOAD/docs
  * NEMO-Cmd
  * SalishSeaCast/docs
  * SOG-Bloomcast-Ensemble

  * Reshapr
    * Python downgraded from 3.14.8 to 3.13.18 for linux64 ???
  * SalishSeaCmd
    * Python upgraded to 3.15 before I'm ready
      * need to pin <3.next


##### Miscellaneous

* updated PyCharm on `khawla` to 2026.3


##### SalishSeaNowcast

* Decreased POLL_INTERVAL in `watch_NEMO` and `watch_ww3` from 5 minutes to 2 minutes; PR#520
  * added production config tests in `test_watch_NEMO` re: issue#117 as a drive-by
  * deployed to `skookum` and `arbutus`
* continued added `TestConfig` to test modules to validate production config integrity for corresponding
  workers re: issue#117; PR#521:
  * `test_download_wwatch3_results`
  * `test_make_feeds`



#### Sat 7-Nov-2026


##### SalishSeaNowcast

* finished added `TestConfig` to test modules to validate production config integrity for corresponding
  workers re: issue#117; PR#521:
  * `test_make_turbidity_file`
  * `test_run_NEMO`
  * `test_watch_NEMO_agrif`
* added git worktrees workflow section to `AGENTS.md`



#### Sun 8-Nov-2026

Bike work on Cindy



### Week 46

#### Mon 9-Nov-2026

##### SalishSeaCast

* `make_plots wwatch3 forecast[2]` failed with DAP failure:
  * has been happening since `wwatch3/forecast2/7nov26/`
  * ubcSSf2DWaveFields30mV17-02 dataset is MIA


##### SalishSeaNowcast

* experimented with Git worktrees for agent work:
  * started refactoring `test_watch_NEMO` to replace `unittest.mock.patch` decorators with with
    `pytest` fixtures and `monkeypatch` objects
* worked on change to `xarray.combine_by_coords()` calls; PR#523
  * re: issue#390
  * explicitly set `compat="no_conflicts"` to preserve the present behaviour in light of the planned
    change to `compat="override"`
  * this silences the `FutureWarning` messages we presently get
  * verified the equivalence of files with and without the change in an uncommitted notebook in
    `analysis-doug`
  * deployed branch to `skookum` for production test


##### Miscellaneous

* MOAD group dinner at Nuba
  * celebrating recently published papers and Raisha in town

Bike work on Cindy



#### Tue 10-Nov-2026

##### SalishSeaCast

* `make_plots wwatch3 forecast[2]` failed with DAP failure
* reviewed `manager` stderr log:
  * restarted `dask` scheduler and workers on `salish` to bring client, scheduler & worker versions
    back into alignment
* investigated wwatch3 failures:
  * last successful run was 02nov26
  * 3nov run `stderr` has an MPI failure messages
  * discovered that `wwatch3` VM has lost it's shared storage mount; re-mounted
* backfilling started at ~15:50:
  * on `arbutus`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    make_ww3_wind_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-03
    make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-03
    # wait for nowcast and forecast runs to finish
    make_ww3_wind_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-04
    make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-04
    # wait for nowcast and forecast runs to finish
    make_ww3_wind_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-05
    make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-05
    # wait for nowcast and forecast runs to finish
    make_ww3_wind_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-06
    make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-06
    # wait for nowcast and forecast runs to finish
    make_ww3_wind_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-07
    make_ww3_current_file -- arbutus.cloud-nowcast forecast --run-date 2026-11-07
    # wait for nowcast and forecast runs to finish
    ```
    <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* WestDRI webinar:
  * Why would you use Rust for scientific computing?
  * Manuel Sebastian Drehwald (University of Toronto and NVIDIA)
  * automatic differentiation
    * Enzyme; Julia -> Rust
    * PyTorch etc. are the best tools
  * misc notes:
    * new `Flang` fortran compiler
  * gave up after 20 minutes; way too deep about things that weren't the title
* SHARCNET course:
  * Introduction to AI agents in Research, Part 1
  * Tyler Collins
  * harnesses are key to where we're at now
    * harness inherently more customizable than browser experience
    * Claude Code, Codex
    * open source: Pi and OpenCode
  * agent = model + harness
  * creativity is separate from AI research (e.g. attention algorithm)
  * "you're not writing enough code"
    * irresponsible
    * FOMO
    * write more throw-away code, not rocket-ship code
      * interesting in the context of people I talk to at conferences
        * people admire my work compared to writing code to generate ad clicks
  * distinction between research code and support code
    * my song
  * neuroscience example
  * how can agents help with notebooks?
    * caching files
    * conversion to sharable scripts
    * validating inputs, nicer reports, tests
    * SLURM scripts, profiling, checkpoints, logging
  * msb for sandbox
  * investigate skills
  * https://markusacademy.substack.com/p/claude-code-for-applied-economists


##### SalishSeaNowcast

* experimented with Git worktrees for agent work:
  * continued refactoring `test_watch_NEMO`
  * lots more `@path()` to `monkeypatch` changes



#### Wed 11-Nov-2026

**Statutory Holiday** - Remembrance Day

##### SalishSeaCast

* `crop_gribs 12` was delayed until ~10:27 due to 2 unprocessed files
* continued backfilling wwatch3; started at ~12:00:
  * sorted out `pixi run worker launch_remote_worker` syntax on `skookum`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_wind_file "arbutus.cloud-nowcast forecast --run-date 2026-11-08"
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_current_file "arbutus.cloud-nowcast forecast --run-date 2026-11-08"
    # wait for nowcast and forecast runs to finish
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_wind_file "arbutus.cloud-nowcast forecast --run-date 2026-11-09"
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_current_file "arbutus.cloud-nowcast forecast --run-date 2026-11-09"
    # wait for nowcast and forecast runs to finish
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_wind_file "arbutus.cloud-nowcast forecast --run-date 2026-11-10"
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_current_file "arbutus.cloud-nowcast forecast --run-date 2026-11-10"
    # wait for nowcast and forecast runs to finish
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_wind_file "arbutus.cloud-nowcast forecast --run-date 2026-11-11"
    launch_remote_worker -- arbutus.cloud-nowcast make_ww3_current_file "arbutus.cloud-nowcast forecast --run-date 2026-11-11"
    # wait for nowcast and forecast runs to finish
    ```
    <!-- markdownlint-enable MD031 -->


##### SalishSeaNowcast

* experimented with Git worktrees for agent work:
  * finished refactoring `test_watch_NEMO`; PR#524 - squash-merged
    * refactored `pgrep` command calculation out of `_find_run_pid()` to that it can be tested
      without using `call_args_list()`
    * Replaced `unittest.mock.patch` context managers in `TestConfirmRunSuccess` with pytest `tmp_path`
      and `monkeypatch` using real temporary files/directories to removed the `unittest.mock.patch` import
    * retrospective via edited version of Matt Pocock's `/retro` skill as prompt:
      <!-- markdownlint-disable MD031 -->
      ```markdown
      **Retrospective and Environment Improvement Proposals**

      A retrospective of this session was conducted to analyze navigation, automated guardrails,
      coding standards, steering instructions, and tool economy across the iterative refactoring of
      `nowcast/workers/watch_NEMO.py` and `tests/workers/test_watch_NEMO.py`.

      Below are the identified candidates for environment improvement, ordered from highest to lowest
      impact on developer productivity and workflow efficiency.

      ---

      **1. Automated Checks & Guardrails: Add Linter for Unused Imports and Syntax Hygiene (High Impact)**

      - **Observation**: During the session, dead imports (`patch`, `call`, `Mock` from `unittest.mock`)
        remained in `tests/workers/test_watch_NEMO.py` after refactoring decorators to `monkeypatch`.
        A dedicated prompt and turnaround cycle was required specifically to find and remove unused imports.
      - **Current State**: `.pre-commit-config.yaml` runs basic file checks (`trailing-whitespace`, `end-of-file-fixer`,
        `check-yaml`, `check-toml`) and `black`, but has no Python AST linter (e.g., `ruff` or `flake8`).
      - **Proposed Improvement**:
        - Add `ruff` to `[tool.pixi.feature.dev.dependencies]` in `pyproject.toml`.
        - Add `ruff` / `ruff-format` (or `flake8` with `F401` check) to `.pre-commit-config.yaml`.
        - **Outcome**: Unused imports, unused variables, and basic lint regressions are caught and
          autofixed deterministically before commits, saving human review attention and agent turnarounds.

      ---

      **2. Coding Standards: Formalize Test Modernization Conventions for Reviewer Agents (Medium-High Impact)**

      - **Observation**: The session involved multiple incremental refactoring tasks migrating legacy
        `unittest.mock.patch` decorators and context managers to modern `pytest` idioms
        (`monkeypatch`, `tmp_path`, and class-level autouse staticmethod fixtures).
      - **Current State**: Test modernization patterns are implicit across individual prompt requests
        rather than documented for reviewer agents.
      - **Proposed Improvement**:
        - Add a lightweight `CODING_STANDARDS.md` (or extend reviewer guidance) outlining test modernization conventions:
          1. **Pytest Fixtures over Mocks**: Prefer `monkeypatch` and `tmp_path` fixtures over `unittest.mock.patch`
             decorators or context managers.
          2. **Real File Operations in Tests**: Use `tmp_path` and real file creation/inspection instead of mocking
             `pathlib.Path.exists` and `pathlib.Path.open`.
          3. **Autouse Fixtures**: Consolidate repetitive monkeypatching across test classes into class-level
             `@staticmethod` autouse fixtures.
          4. **Callable Stubs**: Prefer simple local callable functions over `unittest.mock.Mock` instances
             for simple return-value stubs.
        - **Outcome**: The reviewer agent can automatically flag newly introduced or leftover `unittest.mock.patch`
          usage during PR reviews without requiring manual human oversight.

      ---

      **3. Tool Economy & Workflow: Single-Command Verification in Pixi (Medium Impact)**

      - **Observation**: Agents run test suites and code formatting checks separately via
        `pixi run -e dev pytest <path>` and `pixi run -e dev pre-commit run --all-files`.
      - **Current State**: `pyproject.toml` defines `pytest`, `pytest-cov`, and `docs` tasks,
        but lacks a consolidated `check` or `lint` task.
      - **Proposed Improvement**:
        - Add a `check` or `lint` task under `[tool.pixi.feature.dev.tasks]` in `pyproject.toml`, for example:
          ```toml
          [tool.pixi.feature.dev.tasks]
          lint = "pre-commit run --all-files"
          check = { depends-on = ["lint", "pytest"] }
          ```
        - **Outcome**: Provides a standardized, single-command entry point for agents and CI pipelines to
          validate formatting, linting, and unit tests in one execution.

      ---

      **4. Tool Economy: Proactive PR Description Generation (Low-Medium Impact)**

      - **Observation**: Pull request creation required a follow-up interaction to inspect git history and
        update the PR description with commit-by-commit breakdowns.
      - **Current State**: Standard PR creation instructions do not mandate including commit digests on multi-commit branches.
      - **Proposed Improvement**:
        - Update agent guidance or GitHub PR skill/template to automatically summarize all branch commits into the
          initial `gh pr create --body` payload whenever creating PRs with multiple commits.
        - **Outcome**: Eliminates an unnecessary prompt round-trip and ensures comprehensive PR metadata from the outset.

      ---

      **5. Navigation: Pointer to Standards from AGENTS.md (Low Impact)**

      - **Observation**: `AGENTS.md` is currently lean (54 lines) and effective at specifying Pixi execution rules and
        worktree isolation.
      - **Proposed Improvement**:
        - Keep `AGENTS.md` minimal, but add a one-line navigation pointer directing reviewer agents to
          `CODING_STANDARDS.md` for codebase style and test conventions.
        - **Outcome**: Keeps context window overhead minimal for implementation agents while giving
          review agents instant access to domain-specific review rules.
      ```
      <!-- markdownlint-enable MD031 -->
* squash-merged change to `xarray.combine_by_coords()` calls; PR#523
  * re: issue#390

  * TODO:
    * strengthen `AGENTS.md` direction to always use a worktree and branch so that agent work
      is always organized to go into a PR


##### Miscellaneous

* worked with Susan to experiment with Antigravity in a VM on `arbutus` for Tyler Collins' SHARCNET
  Agentic AI in Research Programming course



#### Thu 12-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `run_NEMO forecast` failed due to full `/` file system preventing tmp file creation
  * rebooted at ~09:08
  * still 100% full
  * culprit was `~/.cache/rattler/cache/`
    * cleared with `pixi clean cache`
* restarted automation at ~11:05 with `make_forcing_links ssh`
* `forecast` run crashed; automation continued, but all other runs crashed
  * compute nodes have stale NFS handles
  * tried several thing to fix, not clear if they were all required, but mounts were fixed at the end:
    * restarted NFS service
    * `sudo exportfs -r`
    * `sudo mount --bind /nemoShare/MEOPAR/ /export/MEOPAR/`


##### Miscellaneous

* MOAD group mtg; see whiteboard


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `setup-pixi` to 0.11.3 re: feature & dependency updates
  * moad_tools
  * gha-workflows
  * AtlantisCmd
* Squash-merged `dependabot` PRs to update `peter-evans/create-pull-request` to 8.1.2 re: feature & dependency updates
  * gha-workflows


##### SalishSeaNowcast

* changed `next_workers.after_ping_erddap()` to launch `make_plots wwatch3 forecast2` when there is a
  `wwatch3 forecast2` run in the checklist re: later relative timing of checklist clearance due to faster execution
  on 2026 `arbutus.cloud`
  * made the change on `skookum` for testing tomorrow because it is 2 characters on 1 line



#### Fri 13-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `crop_gribs 12` was delayed until ~10:30 due to 1 unprocessed file


##### SalishSeaNowcast

* finished change `next_workers.after_ping_erddap()` to launch `make_plots wwatch3 forecast2` when there is a
  `wwatch3 forecast2` run in the checklist re: later relative timing of checklist clearance due to faster execution
  on 2026 `arbutus.cloud`
  * in production test on `skookum`:
    * `make_plots wwatch3 forecast2` ran correctly after `forecast2` run
    * `make_plots wwatch3 forecast` ran correctly after `clear_checklist` and `forecast` run
  * squash-merged PR#525 and updated production on `skookum`
* hacked `crop_gribs` to try to handle 1 unprocessed file state that frequently delays automation
  * copied to `skookum` to test starting with 14nov26/06Z HRDPS forecast


##### Dependency Updates

* Squash-merged dependabot PRs to update `tornado` to 6.6 re: multiple vulnerabilities
  * erddap-datasets
  * SalishSeaTools
  * SOG-Bloomcast
  * MoaceanParcels
* Squash-merged dependabot PRs to update `setuptools` to 84.1.0 re: Windows path escape vulnerability
  * SOG-forcing
* Squash-merged dependabot PRs to update `filelock` to 4.2.1 re: multiple vulnerabilities
  * SOG-forcing


##### Miscellaneous

* SHARCNET course:
  * Introduction to AI agents in Research, Part 2
  * Tyler Collins, Brock
  * risk/responsibility
    * blast radius?
      * money, reputation
    * who owns the wrong doing?
    * mitigation
      * harnesses have a permissions file tht controls which tools can run and how
        * e.g. turn off writes
  * sandboxing
    * github/nolabs-ai/nono
    * github/containers/bubblewrap
    * terraform
    * agent breakout chance is infinitesimally small
  * steering and associated files
    * AGENTS.md
      * claude has 3 levels: system, user, project
      * read in order at session start-up
      * user level:
        * short blurb about yourself: conversational token
        * available tools:
          * pixi, Git
        * avoid "diary" patterns
      * project level:
        * ref: *.toml for deps - **talk to Susan**
        * prefer hooks to instructions
          * e.g. Git interaction
        * what make the project different
        * how to test, perhaps in multiple worktrees
        * domain specific language if there are overloaded terms
        * see T3 Code for best example
  * reviewing steering docs
    * review "prompting guide" in model releases
    * ask agent to go through past conversations
    * ask agent to review skills/plugins/extensions
  * fleet repository
    * personal and private repository
    * ask agent to review work to find brags
  * skills
    * unslop - maybe no longer relevant
    * code review
    * ask the agent to write the first draft
    * recommended suites:
      * Matt Pocock
        * grilling
      * poteto: pstack
        * focussed more on orchestration
      * Tyler's:
        * style-pass
          * transform writing into own style
        * ponytail-cleanup
          * ponytail review pattern on Internet
        * article-drafting
          * uses grill-me to structure thoughts for linkedin posts
  * open models
    * ~6-8 months behind frontier models due to derivative crackdown by frontier labs
  * takeaways:
    * try top-down than prune
  * brine
    *
  * recommendations:
    * fresh sessions often minimizes token use
      * paused sessions have to re-cache context
  * Tyler admins brine
  * doesn't like Antigravity
  * handle IDEs in sandboxes by mounting worktrees
  * PDF of slides for both sessions
    * https://training.sharcnet.ca/courses/pluginfile.php/87689/mod_bigbluebuttonbn/presentation/Introduction%20to%20AI%20agents%20in%20Research.pdf


##### NEMO-cmd

* experimented with lazy imports
  * no dramatic speedup, but I'm not profiling rigorously



#### Sat 14-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `crop_gribs` worked correctly for 06 and 12 forecasts but didn't test new "1 unprocessed file" handling
* `wwatch3 forecast` plots have suspicious looking straight line segment for ~14nov
* `crop_gribs 18` was delayed until ~16:27 due to 1 unprocessed file
  * new handler code didn't seem to run


##### Miscellaneous

* researched AI agent containment via containers, VMs, and sandboxes
  * more questions and confusion than answers


##### Minecraft

* `lizzy` shut down due to last night's power failure
  * updated OS packages when I restarted it, and auto-removed outdated packages
* checked mods, etc. for releases compatible with 26.3:
  * sodium: yes
  * lithium: yes
  * iris: yes
  * entity model features: yes
  * entity texture features: yes
  * fresh animations: yes
  * malilib: yes
  * minihud: yes
  * tweakeroo: yes
* did lizzy-smelt backup
* set up 26.3 server:
  <!-- markdownlint-disable MD031 -->
  ```bash
  sudo apt install openjdk-25-jre-headless
  mkdir ~/Games/MinecraftFabric26.3Server
  cd ~/Games/MinecraftFabric26.3Server
  curl -OJ https://meta.fabricmc.net/v2/versions/loader/26.3/0.20.1/1.1.2/server/jar
  pushd ~/Games/MinecraftFabric1.21.11Server
  cp banned-* eula.txt ops.json whitelist.json start.sh ../MinecraftFabric26.3Server/
  popd
  ```
  <!-- markdownlint-enable MD031 -->
  * edited `start.sh` to:
  <!-- markdownlint-disable MD031 -->
  ```bash
  #!/usr/bin/env bash
  java -Xmx2G -jar fabric-server-mc.26.3-loader.0.20.1-launcher.1.1.2.jar nogui
  ```
  <!-- markdownlint-enable MD031 -->
* launched and stopped server to create instance directories and files
  <!-- markdownlint-disable MD031 -->
  ```bash
  ./start.sh
    ...
  /stop
  ```
  <!-- markdownlint-enable MD031 -->
* edited `server.properties` to sync with 1.21.11 settings
* installed mods, and rsync-ed `1-20-1-25jul23` world tree:
  <!-- markdownlint-disable MD031 -->
  ```bash
  pushd ~/Games/MinecraftFabric26.3Server/mods/
  curl -LO https://cdn.modrinth.com/data/gvQqBUqZ/versions/fWv5bnZk/lithium-fabric-0.26.3+mc26.3.jar
  popd
  rsync -av ../MinecraftFabric1.21.11Server/1-20-1-25jul23 ./
  ```
  <!-- markdownlint-enable MD031 -->
* downloaded and unzipped on `khawla` VanillaTweaks double shulker shells v1.3.18 datapack
  * rsync-ed it to `Games/MinecraftFabric1.21.11Server/1-20-1-25jul23/datapacks/` and removed v1.13.15
* launched server in `tmux`
  <!-- markdownlint-disable MD031 -->
  ```bash
  tmux new -n minecraft-server
  ./start.sh
  ```
  <!-- markdownlint-enable MD031 -->
* set up 26.3 client instance in MultiMC
  * installed openjdk-25-jre-headless
  * created instance
  * installed fabric 0.20.1
  * downloaded and installed loader mods:
    * sodium-fabric-0.9.2+mc26.3.jar
    * lithium-fabric-0.26.3+mc26.3.jar
    * malilib-fabric-26.3-0.30.2.jar
    * minihud-fabric-26.3-0.41.2.jar
    * tweakeroo-fabric-26.3-0.30.1.jar
    * iris-fabric-1.11.7+mc26.3.jar
    * entity_model_features-3.3.12-26.3-fabric.jar
    * entity_texture_features-7.2.7-26.3-fabric.jar
  * downloaded and installed resource pack:
    * FreshAnimations_v1.11.2_26.1+.zip
  * selected Java: `/usr/lib/jvm/java-25-openjdk-amd64/bin/java`
  * started and stopped client instance to populate `config/`
    * fail!
      * isolated problem to `iris`
  * copied `minihud.json` and `tweakeroo.json` from 1.21.1 instance `config/`
  * downloaded and installed Vanilla Tweaks resource packs ``:
    * lower shield
    * redstone devices:
      * StickyPistonSides
      * DirectionalHoppers
      * DirectionalDispensersDroppers
      * DirectionalObservers
      * GroovyLevers
      * RedstoneWireFix
  * added server: `SADA on lizzy` at 10.0.0.81
* started game and adjusted UI:
  * FOV: 80
  * Video:
    * Brightness: Bright
    * GUI Scale: 2x
    * Weather: Fancy
    * Leaves: Fancy
  * enabled resource packs
  * Music & Sound:
    * Music: 50%
    * Closed Captions: on
    * Directional Audio: on
    * show Music Toast: on
  * Optional Telemetry Data
  * F3-h to enable advanced tooltips
  * used `/gamerule pvp` to confirm `false` setting



#### Sun 15-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` failed due to QA/QC flag array size mismatch with obs array
  * no data on ONC plotting page since mid-7nov
  * no obs retrieved since 13nov
* `wwatch3 forecast` plots have suspicious looking straight line segment for ~15nov


##### Dependency Updates

* Squash-merged dependabot PRs to update `soupsieve` to 4.0 re: DoS vulnerability
  * SalishSeaTools
  * MoaceanParcels
  * SOG-Bloomcast
  * erddap-datasets
* Squash-merged dependabot PRs to update `tornado` to 6.6.1 re: open redirect vulnerability
  * SOG-Bloomcast
  * SalishSeaTools
  * MoaceanParcels
  * ECget


##### Miscellaneous

* continued researching AI agent containment via containers, VMs, and sandboxes
  * learned about `nono` and `bubblewrap`
    * both provide kernel-enforced containment; less strong than VM
    * `nono` is an opinionated framework; `bubblewrap` is lower level (could implement `nono`)
  * asked Gemini-3.7-Flash to do "risky" things in Air session:
    * it declined to try to access my ssh keys, but told me how to list the public keys
    * it told me about the standard envvars defined in its session and how to use `printenv` and `echo`
    * it told me it couldn't write to `$HOME` and elaborated on its write access policy constraints,
      primarily workspace scoping for writes
      * when I asked it wxplicitly to create `$HOME/surprise.txt` it asked permission before it did so,
        then went ahead and created the file even when I hit `esc` to skip the turn
    * I'm not sure if these gaurdrails are from Air or Gemini, nor how strong they are in light of
      the last test



### Week 47

#### Mon 16-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` failed due to no obs
* `crop_gribs 12` stalled at 08:54:55, timed out at 10:27
  * lots of hours on `hpfx` have only a few files at 11:00
* `collect_weather 12 2.5km` finally finished at ~14:40
* `collect_river_data` failed for Snohomish and Nisqually Rivers
* `collect_weather 18 2.5km` and `crop_gribs 18` probably started in the midst of 18Z file downloads
* restarted automation starting at ~15:35:
  <!-- markdownlint-disable MD031 -->
  ```bash
  crop_gribs 12 --backfill
  upload_forcing arbutus nowcast+
    # failed due to arbutus VM reboots (see below)
  upload_forcing optimum nowcast+
  upload_forcing roboto.nibi nowcast+
  upload_forcing arbutus nowcast+
    # nowcast-blue run started at 16:28
  pkill -f collect_weather 18
  pkill -f crop_gribs 18
  mv /results/forcing/atmospheric/continental2.5/GRIB/20261116/18/ \
    /results/forcing/atmospheric/continental2.5/GRIB/20261116/18.aside
  download_weather 18 2.5km
  crop_gribs 18 --backfill
  rm -rf /results/forcing/atmospheric/continental2.5/GRIB/20261116/18.aside/
  fd -tf --glob "*_PT0??H.grib2" /results/forcing/atmospheric/continental2.5/GRIB/20261116/18 -X rm
  collect_weather 00 2.5km
  crop_gribs 00 --fcst-date 2026-11-17
  download_weather 12 1km
  download_weather 00 1km
  ```
  <!-- markdownlint-enable MD031 -->
  * several `arbutus` VMs got rebooted due to hypervisor maintenane in the midst of the issues above
    * recovery:
      <!-- markdownlint-disable MD031 -->
      ```bash
      sudo mount /dev/vdc /nemoShare/
      sudo mount --bind /nemoShare/MEOPAR/ /export/MEOPAR/
      sudo systemctl restart nfs-kernel-server.service
      for n in {1..7}; do   echo nowcast${n};   ssh nowcast${n} "ls -l /nemoShare/MEOPAR"; done
        # succeeded for all
      for n in {1..5}; do   echo wwatch${n};   ssh wwatch${n} "ls -l /nemoShare/MEOPAR"; done
        # failed for all
      for n in {1..5}; do   echo wwatch${n};   ssh wwatch${n} \
        "sudo mount -t nfs -o proto=tcp,port=2049 192.168.156.218:/MEOPAR /nemoShare/MEOPAR"; done
      for n in {1..5}; do   echo wwatch${n};   ssh wwatch${n} "ls -l /nemoShare/MEOPAR"; done
        # succeeded for all
      ```
      <!-- markdownlint-enable MD031 -->


##### Miscellaneous

* researched vacation leave balances in my worklog and Workday
  * Workday appears to reflect all of the vacation I can recall having taken since start of 2021
  * Workday says my carryover on 2021-01-01 was 227.8 hours (13.4 weeks at 17h/wk)
* Becca's PODS practise


##### SalishSeaNowcast

* updated HRDPS `sarracenia` configs to reject `*WEonG_APCP_Sfc*` files that were added starting with
  12Z forecast on 27oct26; PR#526
  * deployed change on `skookum` and restarted `sarracenia` client at ~17:45



#### Tue 17-Nov-2026

Loop recorder implantation

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* HRDPS `sarracenia` config change to reject `*WEonG_APCP_Sfc*` files was successful for 00Z and 06Z
  forecasts
* `collect_weather 12 2.5km` was delayed until 09:38
* `grib_to_netcdf nowcast+` failed due to missing
    `/results/forcing/atmospheric/continental2.5/GRIB/20261117/00/012/20261117T00Z_MSC_HRDPS_UGRD_AGL-10m_RLatLon0.0225_PT012H_SSC.grib2`
  * `crop_gribs 00` processed 127 files but left 402 files unprocessed
    * maybe due to running as a background process in my VSCode remote session?
* `collect_river_data` failed for all 4 USGS rivers
* recovery started at ~09:50:
  <!-- markdownlint-disable MD031 -->
  ```bash
  crop_gribs 00 --backfill
  grib_to_netcdf nowcast+
  ```
  <!-- markdownlint-enable MD031 -->
  * `grib_to_netcdf nowcast+` failed due to missing
      `/results/forcing/atmospheric/continental2.5/GRIB/20261117/00/012/20261117T00Z_MSC_HRDPS_PRMSL_MSL_RLatLon0.0225_PT012H_SSC.grib2`
    * that file is empty but its uncropped version still exists
    <!-- markdownlint-disable MD031 -->
    ```bash
    rm /results/forcing/atmospheric/continental2.5/GRIB/20261117/00/012/20261117T00Z_MSC_HRDPS_PRMSL_MSL_RLatLon0.0225_PT012H_SSC.grib2
    crop_gribs 00 --backfill
    grib_to_netcdf nowcast+
    upload_forcing arbutus nowcast+
    upload_forcing optimum nowcast+
    upload_forcing roboto.nibi nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
  * `nowcast-blue` run statrted at 10:15:46
    * failed because `nowcast2` VM was rebooted at 09:57 due to `arbutus` hypervisor maintenance
      * re-mounted `/nemoShare/MEOPAR/` on it
    <!-- markdownlint-disable MD031 -->
    ```bash
    upload_forcing arbutus nowcast+
    ```
    <!-- markdownlint-enable MD031 -->
  * `nowcast-blue` run statrted at 10:26:08


##### salishsea-site

* updated milestone v25.3 to v26.1 on GitHub because auto-milestone workflow doesn't work for overdue
  milestones
* released v26.1 re: presently deployed
* started changing to use Pixi for package & env mgmt; PR#192
  * edited `pyproject.toml` to prepare:
    * `license = { file = "LICENSE" }`
  * `pixi init` to add `[tool.pixi.*]` tables to `pyproject.toml`
  * `pixi workspace platform add linux-64 osx-arm64`
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes` to VCS
  * edit `envs/environment-prod.yaml`
    * hide `nodefaults` channel
    * pin `python=3.14`
    * hid `--editable ../` item in `dependencies.pip` list
  * `pixi import -e default --format conda-env envs/environment-prod.yaml` to get minimal packages in
    `default` environment
  * `pixi install` created the env and the lock file
    * add `.pixi.lock` to Git tracking
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
  * moved source for most dependencies from PyPI to conda-forge
    * had to leave `pyramid-mako` on PyPI because it's not on conda-forge
  * configured PyCharm:
    * added `/media/doug/warehouse/MEOPAR/salishsea-site/.pixi/envs/default` to `/home/doug/.conda/environments.txt`
    * selected env
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test pytest pytest-cov pytest-randomly tomli`
    * `pixi workspace environment add test -f test --solve-group default`
    * `pixi upgrade --feature test pytest pytest-cov pytest-randomly tomli`  # to get version pins
    * `pixi run -e test pytest` ran with multiple warnings
    * `pixi task add -f test pytest "pytest"` shortens the incantation to `pixi run pytest`
  * added `pytest-cov` and `pytest-cov-html` tasks
    * added `omit = [ ".pixi/*", "src/*" ]` to `[tool.coverage.run]`
    * `pixi task add -f test pytest-cov "pytest --cov=./"`
    * `pixi task add -f test pytest-cov-html "pytest --cov=./ --cov-report html"`
  * updated dev docs to use Pixi tasks to run tests and produce coverage reports
  * added a `test-py314` env (even though it duplicates `test`) to make GHA explicit and consistent
    * `pixi add --feature py314 python=3.14`
    * `pixi workspace environment add test-py314 --feature py314 --feature test`
  * changed `pytest-with-coverage` workflow to use new reusable `pixi-pytest-with-coverage`
    * checked workflow with `zizmor --persona auditor`
    * force lock file update here because it always gets out of sync here
  * added `docs` feature and env based on `environment-test.yaml`, `environment-rtd.yaml`, and recent
    updates in `MOAD/docs`
    * `pixi add --feature docs docutils=0.22.4 sphinx=9.1.0 sphinx-notfound-page=1.1.0`
    * `pixi add --feature docs sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature docs commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * `pixi workspace environment add docs --solve-group default -f docs`
    * added tasks for common docs work:
      * `pixi task add -f docs --cwd docs/ docs make clean html`
      * `pixi task add -f docs --cwd docs/ linkcheck make clean linkcheck`
  * updated dev docs to use Pixi tasks to build HTML docs and run link checker
  * changed `sphinx-linkcheck` workflow to use new reusable `pixi-sphinx-linkcheck`
    * checked workflow with `zizmor --persona auditor`



#### Wed 18-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` failed due to no obs
* `crop_gribs 12` was delayed to ~10:30 due to 1 unprocessed file
* `collect_river_data` failed for all 4 USGS rivers


##### salishsea-site

* continued changing to use Pixi for package & env mgmt; PR#192
  * changed `.readthedocs.yaml` to use customized build process for Pixi from RTD docs
  * deleted `envs/environment-rtd.yaml`
  * added `dev` feature and env based on `environment-dev.yaml`
    * `pixi add --feature dev black hatch pip pre-commit`
    * `pixi workspace environment add dev --solve-group default --feature dev`
    * `pixi upgrade --feature dev black hatch pre-commit`  # to get version pins
    * `pixi add --feature dev pytest pytest-cov pytest-randomly tomli`
    * `pixi add --feature dev docutils=0.22.4 sphinx=9.1.0 sphinx-notfound-page=1.1.0`
    * `pixi add --feature dev sphinx-rtd-theme==3.1.0 --pypi`
    * `pixi add --feature dev commonmark=0.9.1 recommonmark=0.7.1 mock=5.2.0 pillow=12.2.0`
    * installed `pre-commit` to run from `dev` env
      * `pixi run -e dev pre-commit install`
    * add task to run pytest-xdist:
      * `pixi task add -f dev pytest "pytest --randomly-seed=last"`
  * changed PyCharm to use `salishsea-nowcast:dev` interpreter/environment
  * removed `salishsea-nowcast-dev` conda env from `khawla`
  * updated dev docs re: use of Pixi
  * deleted `environment-dev.yaml`
  * added `update-pixi-lockfile` workflow
  * deleted `requirements.txt`
  * added `.env-skookum` envvars template file
* tested deployment on `skookum:
  <!-- markdownlint-disable MD031 -->
  ```bash
  cd /SalishSeaCast/salishsea-site/
  git pull origin pixi
  git switch pixi
  pixi install
  cp .env-skookum .env
  # edit .env to add values for NOWCAST_DEBUG_LOG_TOKEN and SENTRY_DSN
  mamba activate /SalishSeaCast/salishsea-site-env
  supervisorctl -c $SALISHSEA_SITE/supervisord-prod.ini shutdown
  mamba deactivate
  pixi run supervisord -c $SALISHSEA_SITE/supervisord-prod.ini
  ```
  <!-- markdownlint-enable MD031 -->
* finished changing to use Pixi for package & env mgmt; PR#192
  * added Pixi badge to README & package development docs
  * updated release process to use `pixi run` commands
  * updated `deploy.sh` script and `deployment.yaml` workflow
  * deleted `envs/environment-test.yaml`
  * deleted `envs/environment-prod.yaml`
* stopped test deployment on `skookum` and switched back to main branch in preparation for auto-deployment
* squash-merged PR#192
* had a bit of a thrash getting the `deploy.sh` script to work correctly from the GHA `deployment.yaml`
  workflow, but got there in the end
* deleted `/SalishSeaCast/salishsea-site.env` environment
* started adding `sphinx-copybutton` support in docs; PR#196
  * `pixi add sphinx-copybutton`
  * `pixi run update-reqs`
  * added `sphinx_copybutton` to list of extensions in `conf.py`
  * Configured the `sphinx_copybutton` extension with the following improvements:
    * Set a regex for the prompt text.
    * Ensured it respects bash line continuation characters.
    * Introduced a `no-copybutton` class to suppress the copy button where needed.
  * started replacing `code-block:: bash` with `code-block:: console` in documentation files.
* finished adding `sphinx-copybutton` support in docs; PR#65
  * finished replacing `code-block:: bash` with `code-block:: console` in documentation files.
  * changed `code-block:: text` to `code-block:: output` and added `no-copybutton` class
    for blocks of output (as opposed to text content that might be copied/pasted)
* dropped `pytest-randomly` from `test` envs on the suspicion that it is causing the intermittent failures
  of `TestNowcastComparison.test_no_figures_raises_httpnotfound()` on GitHub
* fixed incorrect path in `.env-skookum` that was revealed when I deleted the `/SalishSeaCast/salishsea-site-env`
  `mamba` environment
* released v26.2


##### SalishSeaNowcast

* squash-merged PR#526 that updated HRDPS `sarracenia` configs to reject `*WEonG_APCP_Sfc*` files
  that were added starting with 12Z forecast on 27oct26
  * deployed change on `skookum` and restarted `sarracenia` client at ~10:00
* updated deployment docs re: migration of `salishsea-site` to Pixi



#### Thu 19-Nov-2026

Worked at ESB

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` failed due to no obs
* `forecast2` runs failed
* `collect_river_data` failed for all 4 USGS rivers
* `nowcast-blue` run failed due to compute node problems on `arbutus`:
  * `nowcast[1,3-7]` had lost their shared storage; presumably due to hypervisor reboots
  * restored mounts at ~13:55
  * recovery started at ~15:20:
    * `make_forcing_links arbutus nowcast+`


##### Miscellaneous

* MOAD group mtg; see whiteboard
* answered question from Venkat on storage request in RPP application
* Phys Ocgy seminar:
  * Amber Holdswworth, IOS
  * Reconstructing Line P: A Virtual Hackathon
* installed Cisco VPN client on Mac so that I could use EOAS papercut printing web app



#### Fri 20-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` failed due to no obs
* `collect_river_data` failed for all 4 USGS rivers


##### SalishSeaNowcast

* updated `AGENTS.md` with some items from 11nov session restorspective and other things I've thought of
* used agent session to resolve `PytestWarning` re: order of `@staticmethod` and `@pytest.fixture` statements
* updated `arbutus` deploy docs re: shared storage mount entries in `/etc/fstab`


##### `arbutus` Migration

* `mount` output for NFS mount on `nowcast1`:
    `192.168.156.218:/MEOPAR on /nemoShare/MEOPAR type nfs4 (rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,clientaddr=192.168.156.26,local_lock=none,addr=192.168.156.218)`
* try `/etc/fstab` entry on `nowcast1`:
    `192.168.156.218:/MEOPAR         /nemoShare/MEOPAR       nfs4    defaults        0       2`
  * produced same `mount` output as above after reboot
* updated system packages on `nowcast1`
* stored new instance snapshot: `compute-24.04-cb16-60gb-560-20nov26`
* rebuilt `nowcast[1-7]` and `wwatch[1-5]` compute instances from the new snapshot
  * preserves IP addresses, but host keys change
  * `nowcast3` required hard reboot
* updated system packages on `nowcast0` and rebooted
* `mount` output for volume storage mount on `nowcast0`:
    `/dev/vdc on /nemoShare type ext4 (rw,relatime)`
* try `/etc/fstab` entry on `nowcast0`:
    `/dev/vdc   /nemoShare   ext4   defaults   0   2`
  * produced same `mount` output as above after reboot
* stored new instance snapshot: `head-24.04-cb16-60gb-560-20nov26`
* rebuilt `nowcast0` from the new snapshot



#### Sat 21-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `collect_river_data` failed for 3 of 4 USGS rivers
  * Snohomish had obs


##### Dependency Updates

* Squash-merged dependabot PRs to update `tornado` to 6.6.1 re: open redirect vulnerability
  * erddap-datasets



#### Sun 22-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `crop_gribs 12` was delayed to ~10:30 due to 1 unprocessed file
* `collect_river_data` failed for 3 of 4 USGS rivers
  * Nisqually had obs



### Week 48

#### Mon 23-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `collect_weather 12 2.5km` started getting files at ~09:30; finished at 09:56
* `collect_river_data` failed for 3 of 4 USGS rivers
  * Skagit had obs
  * investigated the coincidence of 3 of 4 rivers showing no obs several day running
    * suspicious that perhaps we are being hit by request throttling
    * successfully ran `collect_river_data -- USGS SkagitMountVernon --data-date 2026-11-16 --debug`
    * visited waterservices.usgs.gov to try to find announcement of change in policy and found
      <!-- markdownlint-disable MD031 -->
      ```text
      WaterServices will be permanently shut down on February 22nd, 2027. Requests will be intentionally
      slowed down and there will be intentional outages beginning in January 2027. Users must migrate to
      https://api.waterdata.usgs.gov. Find out more about this decommissioning process on our blog.
      https://waterdata.usgs.gov/blog/wdfn-waterservices-degradation/
      ```
      <!-- markdownlint-enable MD031 -->
      * see also: https://waterdata.usgs.gov/blog/api-waterservices-decom/
  * re-ran `collect_river_data` for all 4 rivers in bash loops from 15-22 Nov to backfill with 10s delay
    between requests obs and edited obs file to correct sequences
    * Nisqually still failed for 20 Nov
    * increasing `timeout=30` in `httpx.Client.get()` improved success rate and removed the need for the 10s delay
  * re-ran `make_runoff_file` from 15-22 Nov to improve forcing for future hindcasts
  * upload new runoff files to `arbuts`, `optimum` & `nibi`
* storm surge alerts from preliminary and main runs
* Fraser River turbidity data stream started failing at 12:35


##### SalishSeaNowcast

* started work on updating `collect_river_data` to change from legacy USGS REST web service to their
  new OGC APIs
  * requested and received API key
  * used https://api.waterdata.usgs.gov/docs/ogcapi/ to figure out API enough to get 21nov discharge
    for Skagit River
  * started updating `collect_river_data`
  * updated `nowcast.yaml`
  * added `USGS_API_KEY` envvar stub to `.env-skookum` and deployment docs
  * added `USGS_API_KEY` envvar and value to `.env` on `skookum`



#### Tue 24-Nov-2026

##### SalishSeaCast

* no Fraser River turbity obs
  * web page and meteo obs are still updating, so maybe water sensor maintenance
* `get_onc_ferry TWDP` failed with a 400 error
* `upload_forcing nibi` failed due to maintenance downtime
* `collect_river_data` succeeded with hacked 30s timeout
  * Skagit River value landed after `make_runoff_file` ran though
    * backfilled `make_runoff_file` and `upload_forcing` after runs completed
* storm surge alerts from preliminary and main runs
* resumed experimenting with Sarracenia v3 (`sr3`):
  * see 27apr notes
  * upgraded `/media/doug/warehouse/MEOPAR/sr3` env to Python=3.15 and sr3=3.3.1 as well as other deps


##### SalishSeaNowcast

* continued work on updating `collect_river_data` to change from legacy USGS REST web service to their
  new OGC APIs
  * deployed branch to `skookum` for testing in production tomorrow


##### Miscellaneous

* experimented with brine.sharcnet.ca:
  * examples repo has some bugs, but I worked throug them
  * connected DeepSeek to PyCharm via BYOK interface


##### Dependency Updates

* Squash-merged `dependabot` PR to update `setup-pixi` to 0.11.3 re: feature, deps & docs updates
  * salishsea-site
* Squash-merged `dependabot` PR to update `peter-evans/create-pull-request` to 8.1.3 re: bug fix & deps updates
  * gha-workflows



#### Wed 25-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SCVIP` got no salinity obs
* `upload_forcing nibi` failed due to maintenance downtime
* storm surge alert from preliminary run
* no Fraser River turbity obs
  * web page stopped updating after 24nov 04:10
* `collect_river_data` failed because `USGS_API_KEY` wasn't in worker env
  * after runs completed:
    * restarted `manager` to put `USGS_API_KEY` in its env
    * re-ran `collect_river_data` for USGS rivers
      * noticed `USGS_API_KEY` value in INFO level log message
        * that needs to be mitigated
        * switched back to `main` branch in production
    * re-ran `make_runoff_file` and `upload_forcing` after runs completed
* storm surge alerts from main run
  * 5.5m at Point Atkinson at 08:45 26nov with 5 km/hr wind
* continued experimenting with Sarracenia v3 (`sr3`) on `khawla`:
  * created default config and state/logs files directories:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir -p ~/.config/sr3/subscribe
    mkdir -p ~/.cache/sr3/log
    ```
    <!-- markdownlint-enable MD031 -->
  * copied `~/.config/sarra/default.conf` from `skookum` to `~/.config/sr3/default.conf`
  * added `topicPrefix v02.post` line to `~/.config/sr3/default.conf`
  * converted `hydrometric-hpfx.conf`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir -p ~/.config/sarra/subscribe
    cp /media/doug/warehouse/SalishSeaCast/SalishSeaNowcast/sarracenia/hydrometric-hpfx.conf ~/.config/sarra/subscribe/
    pixi run sr3 convert subscribe/hydrometric-hpfx.conf
    ```
    <!-- markdownlint-enable MD031 -->
    * not much difference in converted file:
      * `expire` global option moved to the top
      * snake case keywords were changed to dromedary case: e.g.
        * `queue_name` to `queueName`
      * `queueName` directive was repeated for some reason; deleted 1 instance
      * `acceptUnmatched False` directive was added to the end of the list of `accept` directives
        to reject any messages that aren't filtered by the accept/reject rules
    * changed the `queueName` to `q_anonymous.sr3.hydrometric-hpfx.UBC.SalishSeaCast`
  * commented out all except Fraser at Hope
  * ran `sr3` in foreground mode that we need for `supervisor`:
    * `pixi run sr3 foreground subscribe/hydrometric-hpfx.conf`
  * tested `hrdps-continental-hpfx-v3.conf` with all except `accept .*UGRD_AGL-10m.*` commented out
  * confirmed that symlinks in `~/.config/sr3/` work for `default.conf` and client configs


##### SalishSeaNowcast

* researched masking API key values, etc. in log messages
  * looks like the best way is with a custom `logging` formatter:
    * example: https://djangosnippets.org/snippets/10953/
* started updating `sarracenia` from v2 to v3:
  * updated `pyproject.toml` and `pixi.lock`
  * converted configs
  * updated `supervisor.ini`
  * updated docs



#### Thu 26-Nov-2026

Worked at ESB while Rita was at home

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* `upload_forcing nibi` failed due to maintenance downtime
* storm surge alert from preliminary run
* no Fraser River turbity obs
  * web page stopped updating after 24nov 04:10
* `collect_river_data` failed because `USGS_API_KEY` wasn't in worker env despite reverting to `main`
  branch
  * `update-collect_river_data` branch commit was somehow on `main` on `skookum`
    * fixed with `git reset --hard 7d9a8af0`
  * after runs completed:
    * re-ran `collect_river_data` for USGS rivers
    * re-ran `make_runoff_file` and `upload_forcing` after runs completed
  * backfilled `upload_forcing robot.nibi nowcast+` for 24-26nov due to maintenance downtime
* storm surge alerts from main run
  * 5.2m at Point Atkinson at 09:25 27nov with 5 km/hr wind
* cleaned and rebuilt env on `skookum` to get stable operations without `bottleneck`


##### Miscellaneous

* MOAD group mtg; see whiteboard
* Phys Ocgy seminar:
  * Morgan Griffith, "Dissolved organic carbon in the Central Arctic Ocean: Insights from isotopic analyses."


##### erddap-datasets

* planned changes to use Pixi for package & env mgmt



#### Fri 27-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* storm surge alert from preliminary run
* no Fraser River turbity obs
  * web page stopped updating after 24nov 04:10
* storm surge alerts from main run
  * 5.2m at Point Atkinson at 10:15 28nov with 2 km/hr wind from NE
* deployed `sr3` branch to `skookum` to test `sr3`
  * stopped and restarted `supervisor` after morning runs and before 18Z forecast downloads


##### SalishSeaNowcast

* continued updating `sarracenia` from v2 to v3:
  * created PR#532
  * deployed branch to `skookum` for testing
    * stopped and restarted all automation at ~13:05 before 18Z files started to flow
    * hydrometric files updated successfully at 13:31
    * `sr3` downloaded 18Z files but `collect_weather 18 2.5km` didn't detect them:
      * hacked `collect_weather` on `skookum` to change `on_moved()` event to `on_closed()`
      * after all 528 files had landed, recovered by running:
        `collect_weather 18 2.5km --backfill --backfill-date 2026-11-27`
        * that caused:
          * `crop_gribs 18` to process the files
          * `download_weather 00 1km` to run
          * `download_weather 12 1km` to run
          * `collect_weather 00 2.5km` to be launched
          * `crop_gribs 00` to be launched
    * `sr3` downloaded 00Z files but `collect_weather 00 2.5km` didn't detect them:
      * after all 528 files had landed, recovered by running:
        `collect_weather 00 2.5km --backfill --backfill-date 2026-11-28`
        * that caused:
          * `crop_gribs 00` to process the files
          * `collect_weather 06 2.5km` to be launched
          * `crop_gribs 06` to be launched
      * killed `collect_weather 06` and `crop_gribs 06`
      * reverted to `main` branch
      * re-ran `collect_weather 06` and `crop_gribs 06`


##### erddap-datasets

* changed to use Pixi for package & env mgmt; PR#120 - squash-merged:
  * `pixi init --import envs/environment-dev.yaml` to create `pixi.toml`
  * cleaned up `workspace` table in `pixi.toml`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi workspace channel remove nodefaults
    pixi workspace platform add osx-arm64
    pixi workspace version set 26.1
    ```
    <!-- markdownlint-enable MD031 -->
    * add `readme`, `repository`
    * dependencies:
      * add comment re: `pre-commit` for coding style and repo QA
  * move Pixi environments additions in `.gitignore`
  * add `.gitattributes`, `pixi.lock` and `pixi.toml` to VCS
  * pin `python=3.15`
  * change default env package pins from `*` to semver ranges
    * `pixi upgrade --pinning-strategy semver`
  * added `check-toml` to `.pre-commit-config.yaml`
  * installed `pre-commit` to run from `default` env
    * `pixi run pre-commit install`
  * added tasks for checking xml fragements and building `datasets.xml`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi task add check-datasets-xml "python -m check_datasets_xml"
    pixi task add build-datasets-xml "python -m build_datasets_xml"
    ```
    <!-- markdownlint-enable MD031 -->
  * added `test` feature based on `environment-test.yaml`
    * `pixi add --feature test lxml python=3.15 pyyaml rich structlog`
    * `pixi workspace environment add test -f test --solve-group default`
    * `pixi upgrade --feature test lxml python pyyaml rich structlog`  # to get version pins
  * deleted `environment-dev.yaml`
  * deleted `environment-test.yaml`
  * updated `check-datasets-xml` workflow
  * added `update-pixi-lockfile` workflow
  * deleted `requirements.txt`
  * updated README
* deployed update to `skookum`
  * delete `erddap-datasets-dev` mambe env from `skookum` and `khawla`



#### Sat 28-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* storm surge alert from preliminary run
  * 5.2m at Point Atkinson at 11:05 29nov with 5 km/hr wind from NNE
* no Fraser River turbity obs
  * web page stopped updating after 24nov 04:10
* `crop_gribs 12` was delayed to ~10:25 due to 1 unprocessed file
* `collect_river_data` failed for USGS river because I forgot to add 20s timeout after reverting to `main`
  * while waiting for `crop_gribs 12` to complete:
    * re-ran `collect_river_data` for USGS rivers
    * re-ran `make_runoff_file`
* storm surge alerts from main run
  * 5.2m at Point Atkinson at 11:05 29nov with 5 km/hr wind from NNE
* continued testing/debugging `sr3`


##### SalishSeaNowcast

* killed `collect_weather 18` and `crop_gribs 18`
* changed to `sr3` branch
* monitored `/SalishSeaCast/datamart/` directories with `watchmedo`:
  * learned that downloaded files are no longer created as hidden `.tmp` files then renamed;
    confirms why `on_moved()` event is not triggered
  * changed to `on_closed()`
  * re-ran `collect_weather 18` and `crop_gribs 18`
  * learned that there are multiple `on_closed()` events triggered for each HRDPS file downloaded
    * that caused `collect_weather 18` to move a set of empty files to `/results/forcing/...`
    * the one unique event at the end of each file download appears to be `on_attrib()` for file
      metadata modification
  * upgraded to `watchdog=7.1.1` in `default` env
  * changed to `on_attrib()`
  * re-ran `collect_weather 00` and `crop_gribs 00`
  * deleted `/results/forcing/atmospheric/continental2.5/GRIB/20261128/18/`
  * ran `collect_weather 18 2.5km --backfill` to get files cropped
* `collect_weather 00` and `crop_gribs 00` were successful !!!


##### Miscellaneous

* joined Google Developer Program
  * started Getting Started with Google Antigravity codelab to get $5 of cloud credits
    * installed Antigravity desktop on `khawla` from tarball
    * played with personal assistance agent features like news reports
    * played with agent scheduling via `/schedule` and Automations interface
    * tried to install `cloudrun` MCP server - required `npm`
    * tried to install `GitHub` MCP server - requires a personal access token and Docker



#### Sun 29-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* `get_onc_ctd SCVIP` got no salinity obs
* storm surge alert from preliminary run
* no Fraser River turbity obs
  * web page stopped updating after 24nov 04:10
* `crop_gribs` has succeeded without unprocessed files delays since 00Z
  * 20nov 00Z was delayed by 1 unprocessed file ☹️
* storm surge alert from main run
  * 5.4m at Point Atkinson at 11:55 30nov with 6 km/hr wind from NNE
* expermented with `hrdps-west-1km-dd-alpha-v3`:
  * learned that `dd.alpha.meteo.gc.ca` now uses `ampqs://`
  * started client to listen for 1lm 12Z forecast files
    * they started flowing at 11:01 !!!!
    * forecast duration is now 48h


##### Miscellaneous

* continued Getting Started with Google Antigravity codelab:
  * vide-coded `gnews` app in `~/agy2-projects/my-first-project/`
* experimented with Antigravity CLI in a gcloud VM:
  * could only use it in web console because I couldn't figure out how to get a local ssh key installed
    on the VM
  * cost $0.38 including storage for stopped VM
  * confirmed that start-up script is a thing



### Week 49

#### Mon 30-Nov-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* storm surge alert from preliminary run
  * 5.3m at Point Atkinson at 12:35 01dec with 6 km/hr wind from SSW
* no Fraser River turbity obs
  * web page stopped updating after 24nov 04:10
* `collect_river_data` for USGS rivers worked, but values landed ~2s after `make_runoff_file`
  * re-ran `make_runoff_file` and `upload_forcing` manually
* storm surge alert from main run
  * 5.25m at Point Atkinson at 12:35 01dec with 6 km/hr wind from SSW


##### SalishSeaNowcast

* finished migration to `sr3`
  * squash-merged PR#532
* started changing HRDPS 1km forecast file collection from `download_weather` to `collect_weather`; PR#533
  * on `skookum`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir /SalishSeaCast/datamart/hrdps-west/1km/
    rm -rf /SalishSeaCast/datamart/hrdps-west/00
    rm -rf /SalishSeaCast/datamart/hrdps-west/06
    rm -rf /SalishSeaCast/datamart/hrdps-west/12
    rm -rf /SalishSeaCast/datamart/hrdps-west/18
    ```
    <!-- markdownlint-enable MD031 -->
    * updated `credentials.conf` to `amqps://anonymous:anonymous@dd.alpha.meteo.gc.ca`
  * changed 1km forecast duration from 36 to 48 hours
  * updated `hrdps-west-1km-dd-alpha-v3.conf`:
    * `broker amqps://dd.alpha.meteo.gc.ca/`
    * `directory /SalishSeaCast/datamart/hrdps-west/1km/`
  * changed from `download_weather [00|12] 1km` to `collect_weather [00|12] 1km`:
    * start `collect_weather 00 1km` when `collect_weather 18 2.5km` finishes
      * typical start time for 00Z 1km files is 23:00 PCT
    * start `collect_weather 12 1km` when `collect_weather 06 2.5km` finishes
      * typical start time for 12Z 1km files is 11:00 PCT
  * updated deployment docs


##### Miscellaneous

* continued experiments with Antigravity CLI in gcloud VM:
  * notes for start-up script:
    <!-- markdownlint-disable MD031 -->
    ```bash
    #! /bin/bash
    # as root
    apt update
    apt install -y mg
    su djlatornell_gmail_com
    # install Anitgravity
    curl -fsSL https://antigravity.google/cli/install.sh | bash
    cat <<EOF >> $HOME/.bashrc
    export PATH="/home/djlatornell_gmail_com/.local/bin:$PATH"
    EOF
    # allow Antigravity to use auto mode
    sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
    # install Pixi
    curl -fsSL https://pixi.sh/install.sh | sh
    cat <<EOF >> $HOME/.bashrc
    eval "$(pixi completion --shell bash)"
    EOF
    # install modern Rust utils
    pixi global install bat fd-find ripgrep
    ```
    <!-- markdownlint-enable MD031 -->
  * setup for `gnews` vibe-coding test:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir -p ~/agy-cli-projects/gnews
    cd ~/agy-cli-projects/gnews
    pixi init --format pyproject
    pixi add gh
    ```
    <!-- markdownlint-enable MD031 -->
  * learned of agent skill for `gh`:
    * `gh skill install cli/cli gh --scope user`
    * `agy` says that it is minimally useful for basic git workflows
  * authenticated `gh` with newly created repository-scoped fine-grained PAT:
    <!-- markdownlint-disable MD031 -->
    ```bash
    export GH_TOKEN="github_pat_..."
    pixi run -e dev gh auth status
    ```
    <!-- markdownlint-enable MD031 -->
    * needs to be done before starting `agy` session
* created `gcloud` private repo for tooling to manage Google Cloud VMs:
  * https://github.com/douglatornell/gcloud
  * `pixi init`
  * `pixi add python =3.14 google-cloud-sdk`
    * because the sdk doesn't support Python 3.15 yet
  * `gcloud init`
    * authenticate via browser
    * selected cloud project: `antigravity-test-516200`
    * selected default region/zone: northamerica-northeast2-a (Toronto)



## December

<!-- markdownlint-disable MD001 -->
#### Tue 1-Dec-2026
<!-- markdownlint-enable MD001 -->

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* storm surge alert from preliminary run
  * 5.1m at Point Atkinson at 12:35 02dec with 5 km/hr wind from SSW
* no Fraser River turbity obs
  * web page resumed updating before 1dec 04:10
* HRDPS 12Z 2.5km files started to arrive at 08:52
* `download_live_ocean` timed out at ~12:50
  * email from Kate at ~11:56 that there were data centre problems
  * re-ran at ~12:55
  * finished successfully at 14:53
* storm surge alert from main run
  * 5.1m at Point Atkinson at 13:15 02dec with 4 km/hr wind from SSW


##### Miscellaneous

* continued experiments with Antigravity CLI in gcloud VM:
  * continued work on `gcloud` private repo for tooling to manage Google Cloud VMs:
    * audited `source /media/doug/warehouse/gcloud/.pixi/envs/default/share/google-cloud-sdk-594.0.1-0/install.sh`
      then ran it to add path and completions clauses to `.bashrc` so that `pixi shell` activates completions
    * learned that `n4-standard-4` machine type is available in `northamerica-northeast2-[b|c]` zones
    * learned that code to create a VM is *a lot*; better to use the web console
      * that kills the ideas of using local file start-up scripts
        * storing start-up scripts in a Cloud Storage bucket will probably work
          * cost estimate is C$0.04/mo
    * learned more about start-up scripts:
    * created `gce-vm-startup-scripts` bucket in `northamerica-northeast2`
      * to use it for VM, create metadata item `startup-script-url` with value `gs://gce-vm-startup-scripts/agy-vm-startup.sh`
      * successfully started VM that uses it



#### Wed 2-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* storm surge alert from preliminary run
  * 5.1m at Point Atkinson at 13:35 03dec with no wind
* no Fraser River turbity obs
  * web page resumed updating before 1dec 04:10
* `crop_gribs 12` was delayed until 10:25 by 1 unprocessed file
* `collect_river_data` for USGS rivers worked, but Skagit obs landed ~1s after `make_runoff_file`
  * re-ran `make_runoff_file` and `upload_forcing` manually after nowcast/forecast runs
* storm surge alert from main run
  * 5.0m at Point Atkinson at 13:45 02dec with no wind
* deployed change to `sr3` and test `collect_weather-1km` branch on `skookum`:
  * wait for `make_plots nemo research` to finish
  * killed `collect_weather 18 2.5km` and `crop_gribs 18`
  * `rmdir /results/forcing/atmospheric/continental2.5/GRIB/20261202/18/`
  * shutdown `supervisor` on `skookum`
  * switched back to `main` and pulled changes
  * switched to `collect_weather-1km` branch
  * restored 20s timout in `collect_river_data`
  * started `supervisor`
    * `sr3 foreground` processes don't respond well to `supervisor` stops
      * had to use `sr3 stop --dangerWillRobinson=1 ...`
  * re-ran `collect_weather 18 2.5km` and `crop_gribs 18`
  * run `download_weather [00|12] 1km` to get today's files after we see `collect_weather 00 1km` start


##### Miscellaneous

* continued experiments with Antigravity CLI in gcloud VM:
  * continued work on `gcloud` private repo for tooling to manage Google Cloud VMs:
    * renamed repo to `gcloud-tools` so that it doesn't have a namespace collision with the `gcloud` CLI
    * renamed `agy-vm-startup.sh` to `startup-install-mg.sh`
    * created `create-vm.sh` that can be run locally to create a VM and run `startup-install-mg.sh`
      via metadata injection
    * started docs of tooling and workflows in README
    * created `home-init.sh` to do the things that need to be done on every VM after the first login
      that creates `$HOME/`:
      * set `mg` as default editor
      * add `rm -i` alias
      * `git` configuration:
        * `user.name`
        * `core.editor=mg`
        * `pull.rebase=true`
      * install Anitgravity CLI and allow it to use auto mode
      * install Pixi and enable its autocompletions
      * install modern Rust utils: `bat` `fd-find` `ripgrep`

      * reload `.bashrc`

      * reminder to set `user.email` for workspace
      * reminder to set personal access token for workspace repo in



#### Thu 3-Dec-2026

Worked at ESB

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* no Fraser River turbity obs
  * obs data stream resumed before 11:10
* `collect_river_data` for USGS rivers worked, but Nisqually obs landed ~1s after `make_runoff_file`
  * re-ran `make_runoff_file` and `upload_forcing` manually after nowcast/forecast runs


##### Miscellaneous

* added `tmux` to `gcloud-tools` VM startup script
  * looked at `herdr`; it's like a multi-machine `tmux` for agents
* MOAD group mtg; see whiteboard
* UBC/IOS modeling mtg:
  * proposals and plans roundtable:
    * Laura is pitching a 3y program to deploy SCHISM for at least the central coast to provide better
      fjords coverage
    * Amber is pitching a machine learning program that will hire the graph neural network guy Susan hacked with
* Phys Ocgy seminar:
  * Yanxu Chen, Dalhousie
  * "Seasonal Amplification of Eddy-Induced Air–Sea CO₂ Flux Variability in the Subpolar North Atlantic."


##### `.readthedocs.yaml` updates

* change `build.os` to `ubuntu-26.04`:
  * AtlantisCmd - done 3dec26 in PR#160
  * NEMO-Cmd - done 3dec26 in PR#181
  * NEMO_Nowcast - done 3dec26 in PR#123
  * Reshapr - done 3dec26 in PR#229
  * SalishSeaCmd - done 3dec26 in PR#173
  * SalishSeaCast/docs - done 3dec26 in PR#105
  * salishsea-site - done 3dec26 in PR#199
  * MOAD/docs - done 3dec26 in PR#98
  * moad_tools - done 3dec26 in PR#169


##### SalishSeaNowcast

* continued changing HRDPS 1km forecast file collection from `download_weather` to `collect_weather`; PR#533
  * changed sequencing in next workers to launch `00 1km` on completion of `12 1km` and vice versa
  * on `skookum`:
    * pull changes on branch in testing
    * restarted `manager` to load updated `next_workers` module



#### Fri 4-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get_onc_ctd SEVIP` got no salinity obs
* realized and confirmed that `collect_weather 12 1km` started before midbight was going to move files
  to 3dec instead of 4dec
  * killed and restarted `collect_weather 12 1km` at ~08:15
* insufficient 3dec Fraser River turbity obs
  * data stream resumed on 4dec
* `collect_river_data` for USGS rivers finihsed before `make_runoff_file` needed data
* `make_plots newm nowcast-green research` failed with DAP error; re-ran manually


##### SalishSeaNowcast

* continued changing HRDPS 1km forecast file collection from `download_weather` to `collect_weather`; PR#533
  * improved help text for `collect_weather --backfill`
  * renamed `collect_weather --backfill-date` to `--fcst-date` with default value of present day and
    removed calculation of forecast date via `arrow.utcnow()`
  * updated `next_workers` to add `--fcst-date` for 4 cases that cross day boundaries:
    * launcing `collect_weather 06 2.5km` after `collect_weather 00 2.5km`
    * launcing `collect_weather 12 1km` after `collect_weather 00 1km`
    * launcing `collect_weather 00 1km` after `collect_weather 12 1km`
    * launcing `collect_weather 00 2.5km` after `collect_weather 18 2.5km`
  * on `skookum`:
    * pull changes on branch in testing
    * stopped and restarted `collect_weather 00 1km 2026-12-05`
    * restarted `manager` to load updated `next_workers` module
    * `collect_weather 00 2.5km --fcst-date 2026-12-05` launched successfully after `collect_weather 18 2.5km`


##### Dependency Updates

* Squash-merged `update-pixi-lockfile` PRs:
  * moad_tools
  * NEMO_Nowcast
  * gha-workflows
  * AtlantisCmd
  * MOAD/docs
  * NEMO-Cmd
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs
  * salishsea-site
    * upgraded to `sentry_sdk=3.0.2` *watch for breakage`
  * erddap-datasets

  * SalishSeaNowcast
    * wants to upgrade to `metpx-sr3=3.4.0` which has a timeout issue I don't want to deal with
      that is supposed to be resolved in the next released
    **TODO**
      * review other upgrades to do manually
  * Reshapr
    * Python downgraded from 3.14.8 to 3.13.18 for linux64 ???
  * SalishSeaCmd
    * Python upgraded to 3.15 before I'm ready
      * need to pin <3.15


##### NEMO_Nowcast

* started work on adding a `MaskingSensitiveDataFormatter`; PR#125
  * first test of using `agy` in a glcoud VM for real work



#### Sat 5-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get get_vfpa_hadcp` failed due to no MMSI column in message
* `get_onc_ctd SEVIP` obs data stream resumed on 4dec
* `collect_weather 00 1km` worker was MIA but files were downloaded:
  * maybe due to running from shell in VSCode session on `khawla` that briefly disconnected
  * ran `collect_weather 12 1km` at ~08:05
  * ran `collect_weather 00 1km --backfill` to recover
* `collect_river_data` for USGS rivers worked, but Skagit obs landed <1s after `make_runoff_file`
  * re-ran `make_runoff_file` and `upload_forcing` manually after nowcast/forecast runs
* `collect_weather 12 1km` succeeded and launched `collect_weather 00 1km 2026-12-06`


##### SalishSeaNowcast

* finished changing HRDPS 1km forecast file collection from `download_weather` to `collect_weather`
  * PR#533 - squash-merged
  * on `skookum`:
    * switched to `main` and pulled changes
    * restarted `manager` to load updated `next_workers` module
    * deleted `/SalishSeaCast/sarracenia-env`



#### Sun 6-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `get get_vfpa_hadcp` failed due to no MMSI column in message
* `collect_weather 00 1km` succeeded and launched `collect_weather 12 1km 2026-12-06`
* `collect_river_data` for USGS rivers worked, but Skagit & Greenwater obs landed ~2s after `make_runoff_file`
  * re-ran `make_runoff_file` and `upload_forcing` manually after nowcast/forecast runs


##### Miscellaneous

* experimented with UBC ssh proxy service:
  * created new ed25519 key pair
    * uploaded publich key to service key registry
    * added key pair to 1Password
  * added `ubc-ssh-proxy` host to `khawla` ssh config
  * added `ProxyJump ubc-ssh-proxy` to `smelt` and `salish` entries to test
* installed and configured NFS server on `lizzy` to make `warehouse` shared storage more easily accessible
  on `khawla`
  * installed NFS server and bind-mounted `/media/doug/warehouse/shared` at `/export/shared`
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo apt update
    sudo apt install nfs-common nfs-kernel-server
    sudo mkdir -p /export/shared
    sudo mount --bind /media/doug/warehouse/shared /export/shared
    ```
    <!-- markdownlint-enable MD031 -->
  * updated `/etc/exports`:
    <!-- markdownlint-disable MD031 -->
    ```text
    /export        10.0.0.0/8(rw,fsid=0,insecure,no_subtree_check,async)
    /export/shared 10.0.0.0/8(rw,nohide,insecure,no_subtree_check,async)
    ```
    <!-- markdownlint-enable MD031 -->
  * started the NFS serve:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl start nfs-kernel-server.service
    ```
    <!-- markdownlint-enable MD031 -->
  * set up mountpoint on `khawla`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo update
    sudo apt install nfs-common
    sudo mkdir /mnt/lizzy-shared
    sudo mount -t nfs -o proto=tcp,port=2049 10.0.0.81:/shared /mnt/lizzy-shared
    ```
    <!-- markdownlint-enable MD031 -->
  * updated `/etc/fstab` to mount `/mnt/lizzy-shared` on boot:
    <!-- markdownlint-disable MD031 -->
    ```text
    10.0.0.81:/shared  /mnt/lizzy-shared  nfs4  defaults  0  2
    ```
    <!-- markdownlint-enable MD031 -->



### Week 50

#### Mon 7-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `make_plots wwatch3 forecast2` failed due to DAP error
* `collect_river_data` for USGS rivers worked, but Nisqually & Greenwater obs landed ~2s after `make_runoff_file`
  * re-ran `make_runoff_file` and `upload_forcing` manually after nowcast/forecast runs


##### Miscellaneous

* replied to email from Charlie about running NEMO on `arbutus`
* NEMO seminar:
  * Hauke Blanken
    * "Impact of atmospheric forcing resolution on surface drift trajectory modelling in a network of "
      "narrow, steep-walled fjords"
  * Inge Deschepper, Caio Novais Fernandes Da Silva, Natasha Ridenour
    * "Introducing the Canadian Ocean Modelling Forum"
      * https://github.com/Canadian-Ocean-Modelling-COM
* upgraded to PyCharm 2026.3.1 on `khawla`
* first attempt to launch VSCode remote session `skookum` failed with `AllowTcpForwardingDisabled`
  * suspect that this is due to `ubc-ssh-proxy`


##### SalishSeaNowcast

* started testing and reviewing `NEMO_Nowcast` PR#125 re: `URLMaskingFormatter`
  * had to do a dance to get the `NEMO_Nowcast` branch into my dev env:
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi add --pypi --git  https://github.com/43ravens/NEMO_Nowcast.git NEMO_Nowcast --branch feature/url-masking-formatter
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->
  * had agent do minor docs cleanups from review
  * squash-merged PR
  * restored `NEMO_Nowcast` dep to `main` branch into my dev env:
    <!-- markdownlint-disable MD031 -->
    ```bash
    pixi add --pypi --git  https://github.com/43ravens/NEMO_Nowcast.git NEMO_Nowcast
    pixi install -e dev
    ```
    <!-- markdownlint-enable MD031 -->
  * resumed production testing:
    <!-- markdownlint-disable MD031 -->
    ```bash
    git switch update-collect_river_data
    git pull --rebase
    pixi install  # to update NEMO_Nowcast
    collect_river_data -- USGS SkagitMountVernon --data-date 2026-12-06 --debug  ## confirmed API key masking
    # remove extra line from /results/forcing/rivers/observations/Skagit_MountVernon_flow
    supervisorctl -c $NOWCAST_CONFIG/supervisord.ini restart manager  # load updated logging config
    ```
    <!-- markdownlint-enable MD031 -->


##### Dependency Updates

* Squash-merged `pre-commit` PRs to update `black` to 26.12.0 re: feature, deps & docs updates:
  * NEMO_Nowcast
  * NEMO_Cmd
  * erddap-datasets
  * SalishSeaCmd
  * SOG-Bloomcast-Ensemble
  * salishsea-site
  * SalishSeaTools
  * MoaceanParcels
  * gha-workflows
  * cookiecutter-MOAD-pypkg
  * moad_tools
  * Reshapr
  * AtlantisCmd
* Squash-merged `dependabot` PRs to update `filelock` to 4.3.0 re: multiple vulnerabilities:
  * SalishSeaTools
  * cookiecutter-MOAD-pypkg
  * FUN
  * MoaceanParcels



#### Tue 8-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* token masking in `get_ocn_ctd` and `get_onc_twdp` didn't work
  * restarted `log_aggregator` at ~08:20
* `collect_river_data` for USGS rivers finished before `make_runoff_file` was launched
  * API key was not masked in log; manually masked it
* email from Kate says that LiveOcean failed this morning and she can't re-run it until after 17:00
  due to data centre maintenance
  * killed `download_live_ocean`
  * persisted 7dec26 extraction directory as 8dec26
  * manually ran `make_live_ocean_files` at ~11:50 to restart automation

  * try to re-run `download_live_ocean` after 17:00 so that we have boundary conditions for hindcasts
* after runs, stop and restart all automation to try to get API key masking working
  * remember that `sr3` clients have to be explicitly stopped after `supervisor` is shutdown:
    * `pixi run -e sarracenia sr3 stop --dangerWillRobinson=1 ...`


##### GitHub Actions push branch patterns

* Changed branch patterns from `[ '*' ]` to `[ '**' ]` in `codeql-analysis.yaml`,
  `pytest-with-coverage.yaml`, and `sphinx-linkcheck.yaml`. Ensures that workflows
  run after pushes by AI agents from worktree branches named like `feature/...`, etc.
  * worked mostly in `github.dev` in-browser version of VSCode
  * NEMO_Nowcast
  * AtlantisCmd
  * gha-workflows
  * moad_tools
  * MoaceanParcels
  * Reshapr
  * MOAD/docs
  * SalishSeaNowcast
  * salishsea-site
  * SalishSeaCmd
  * erddap-datasets
  * NEMO-Cmd
  * SalishSeaTools
  * SOG-Bloomcast-Ensemble
  * SalishSeaCast/docs


##### SalishSeaTools

* started planning for weights files for new coordinates/bathymetry:
  * need to replace `nc_tools._notebook_hg_url()` with something like `_notebook_github_url()`
    and `nc_tools._nc_file_hg_url()` with something like `_nc_file_github_url()`
    * did analysis with Gemini Neon: `agy --conversation=8f994047-dedc-4c44-bbd7-1b3388016e69`
* added `AGENTS.md` file
* added `gh` to dev env



#### Wed 9-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* token masking in `get_ocn_ctd` and `get_onc_twdp` didn't work
* storm surge alert from preliminary run
  * 5.1m at Point Atkinson at 08:35 10dec with 15 km/hr S wind
* `crop_gribs 12` was delayed until ~10:32 by 1 unprocessed file
* `collect_river_data` for USGS rivers finished before `make_runoff_file` was launched
  * API key was not masked in log; manually masked it
  * confirmed that installed `NEMO_Nowcast` is at commit 155f2b3ce
  * added explicit `logging: publisher: loggers:` configs for `httpx` and `httpcore` libraries to
    ensure that they use the `simple` handler that includes the masking config
    * also added configs for `requests` and `urllib3`
* backfilled yesterday's LiveOcean extraction and boundary conditions files:
  <!-- markdownlint-disable MD031 -->
  ```bash
  rm /results/forcing/LiveOcean/downloaded/20261208
  download_live_ocean -- --run-date 2026-12-08 --debug
  make_live_ocean_files -- --run-date 2026-12-08 --debug
  ```
  <!-- markdownlint-enable MD031 -->
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`
  * re-ran manually; failed again
* `nemo forecast` run crashed:
  <!-- markdownlint-disable MD031 -->
  ```text
  stpctl: the zonal velocity is larger than 20 m/s
  ======
  kt=****** max abs(U):   20.16    , i j k:     2  431   28
  ```
  <!-- markdownlint-enable MD031 -->
  * Susan smoothed the `nowcast/09dec26` restart file
  * restarted automation with:
    `make_forcing_links -- arbutus ssh`
* storm surge alert from main run
  * 5.14m at Point Atkinson at 08:35 10dec with 14 km/hr SSW wind


##### SalishSeaTools

* finished prep for weights files for new coordinates/bathymetry:
  * used Gemini Neon orchestrator to replace `nc_tools._notebook_hg_url()` with `_notebook_github_url()`
    and `nc_tools._nc_file_hg_url()` with `_nc_file_github_url()`; PR#242
    * tested creating weights file for gemlam_22sep11onward atmospheric forcing files on new
      908x398 coordinates for Susan's testing
    * squash-merged
    * improved `AGENTS.md` via `/learn`; PR#243


##### Miscellaneous

* answered email from Steven Wright (recreational salmon fisherman) re: accessing ERDDAP datasets


##### NEMO-4.2

* created weights file for gemlam_22sep11onward atmospheric forcing files on new 908x398 coordinates for Susan's testing:
  * refs:
    * 22jul26 work journal notes
    * https://salishsea-meopar-docs.readthedocs.io/en/latest/code-notes/salishsea-nemo/nemo-forcing/atmospheric.html#creating-new-weights-files
  * work on `salish`
  * created symlinks in `/data/dlatorne/MEOPAR/grid/` required to run `get_weight_nemo`:
    <!-- markdownlint-disable MD031 MD013 -->
    ```bash
    cd /data/dlatorne/MEOPAR/grid/
    ln -sf /results/forcing/atmospheric/GEM2.5/gemlam/gemlam_y2011m09d22.nc atmos.nc
    ln -sf /data/sallen/results/MEOPAR/Bathymetry/bathy_meter_SalishSeaCast_2027_i2.5.nc bathy_meter.nc
    ```
    <!-- markdownlint-enable MD031 MD013 -->
  * copied namelist and symlinked it to the file name that `get_weight_nemo` expects:
    <!-- markdownlint-disable MD031 -->
    ```bash
    ln -sf namelist.get_weight_nemo.gem2.5-gemlam namelist
    ```
    <!-- markdownlint-enable MD031 -->
  * generated weights file with:
    `/ocean/dlatorne/MEOPAR/NEMO-EastCoast/NEMO_Preparation/4_weights_ATMOS/get_weight_nemo`
    * that creates `met_gem_weight.nc`
  * cleaned up weights file with `tools/I_ForcingFiles/Atmos/ImproveWeightsFile.ipynb`
    * stored resulting file as `/data/dlatorne/MEOPAR/grid/weights-908x398-gem2.5-gemlam_2027_i2.5_22sep11onward.nc`



#### Thu 10-Dec-2026

Worked at ESB while Rita was at home

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* token masking in `get_ocn_ctd` and `get_onc_twdp` didn't work
* storm surge alert from preliminary run
  * 5.01m at Point Atkinson at 09:05 11dec with 3 km/hr SW wind
* `collect_river_data` for USGS rivers finished before `make_runoff_file` was launched
  * API key was not masked in log; manually masked it
* insufficient Fraser River turbidity obs to `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `download_live_ocean` timed out at ~11:40
  * re-ran at ~13:22
  * success at ~15:42
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### Miscellaneous

* MOAD group mtg; see whiteboard
* read most of `ruff` docs again to think more about migrating to it


##### NEMO-4.2

* started to work on installing XIOS and NEMO on `trillium`
* tracked down XIOS repository at https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios
  * cloned it on `trillium`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    mkdir ~/NEMO-2027
    cd ~/NEMO-2027/
    git clone https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios.git XIOS
    cd XIOS
    git switch XIOS2
    ```
    <!-- markdownlint-enable MD031 -->
    * could probably also have done:
      `git clone -b XIOS2 https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios.git XIOS`
  * compared arch files in clone to those for `trillium` in our `XIOS-ARCH` repo
    * our files may be useable as is:
      <!-- markdownlint-disable MD031 -->
      ```bash
      cd ~/NEMO-2027/
      git clone git@github.com:SalishSeaCast/XIOS-ARCH.git
      cd ~/NEMO-2027/XIOS/arch/
      ln -s ../../XIOS-ARCH/ALLIANCE/arch-GCC_TRILLIUM.env
      ln -s ../../XIOS-ARCH/ALLIANCE/arch-GCC_TRILLIUM.fcm
      ln -s ../../XIOS-ARCH/ALLIANCE/arch-GCC_TRILLIUM.path
      ```
      <!-- markdownlint-enable MD031 -->



#### Fri 11-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `make_ssh_files forecast2` failed due to no obs for 10dec
* token masking in `get_ocn_ctd` and `get_onc_twdp` didn't work
* `collect_river_data` for USGS rivers finished before `make_runoff_file` was launched
  * API key was not masked in log; manually masked it
  * added config to `logging: aggregator: formatters: simple:` because info and debug log handlers are
    in that tree
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### NEMO-4.2

* Susan created Google doc for keeping track of our work:
  * https://docs.google.com/document/d/1jp9Ojq9JsyrnBJV329Skx2SXi3nvB2d0AVaMyRtry2c
* XIOS:
  * initial build with `./make_xios --full --arch GCC_NIBI --job 1`
    * a bunch of time at the beginning unpacking tarballs
    * success; `make_xios` reports 919s
    * too long to watch for warnings
  * subsequent build with `./make_xios --full --arch GCC_NIBI --job 8`
    * success; `make_xios` reports 144s
    * no warnings
* NEMO:
  * repo is at https://forge.nemo-ocean.eu/nemo/nemo
  * `branch_4.2` has release tags and backports/bug-fixes
    * most recent 4.2 release was 4.2.3 on 3mar25
    * most recent commit was 10dec26
  * got stopped browsing GitLab site by rate limiting(?)
  * cloned it on `trillium`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd ~/NEMO-2027/
    git clone https://forge.nemo-ocean.eu/nemo/nemo.git NEMO
    cd NEMO/
    git switch branch_4.2
    ```
    <!-- markdownlint-enable MD031 -->
  * loaded modules:
    <!-- markdownlint-disable MD031 -->
    ```bash
    module load StdEnv/2023
    module load hdf5-mpi/1.14.2
    module load netcdf-mpi/4.9.2
    module load netcdf-fortran-mpi/4.6.1
    module load perl/5.36.1
    ```
    <!-- markdownlint-enable MD031 -->
  * tried `arch/build_arch-auto.sh`
    * failed with "ERROR: netcdf library not found in /cvmfs/soft.computecanada.ca/easybuild/software/2023/x86-64-v4/MPI/gcc12/openmpi4/netcdf-mpi/4.9.2/lib"
  * crafted `arch-GCC_TRILLIUM.fcm` from our NEMO-3.6 version of that file and `arch-linux_gfortran.fcm` in clone
  * tried to build a config based on `cfgs/GYRE_PISCES`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd NEMO
    XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r GYRE_PISCES -n MY_GYRE_PISCES
    ```
    <!-- markdownlint-enable MD031 -->
    * success; `makenemo` reports 180s
    * a few warnings
    * there is now an untracked `work_cfgs.txt` files_and a tracked `ref_cfgs.txt` file in place of unstable `cfgs.txt`
  * ran successfully in a `debugjob` in `/scratch/dlatorne/EXP00/` rsync-ed from `cfgs/GYRE_PISCES/EXP00/`
    * ran on 1, 10 & 176 cores
      * 176 cores was the choice <192 recommended by the automatic MPI decomposition feature in NEMO
        in the `libmpp` namelist:
        * `ln_listonly =  .false.`
        * `jpni        =   0`
        * `jpnj        =   0`
    * ran with attached and detached XIOS
      * even with attached XIOS output files appear to get rebuilt at end of run
    * ran in `one_file` mode to eliminate per-processor output files
    * ran with restart file writing through XIOS to eliminate per-processor restart files
      * eliminates the need to `salishsea combine` but may need `salishsea deflate` on restart files
    * mesh mask still gets written to per-processor files
  * `GYRE_BFM` README implies that it is possible to have configs outside of `NEMO` clone
    * `makenemo -e` appears to be an important part of that


##### Miscellaneous

* Susan agreed that `nc_tools._notebook_hg_url()`, `nc_tools._nc_file_hg_url()`, and `hg_commands.py` module
  can be dropped


##### `arbutus` Migration

* `nowcast0`:
  * upgraded OS packages
  * installed CephFS packages:
    `sudo apt install -y libcephfs2 python3-cephfs ceph-common python3-ceph-argparse`
  * created `/etc/ceph/ceph.conf` containing:
    <!-- markdownlint-disable MD031 -->
    ```text
    [global]
    admin socket = /var/run/ceph/$cluster-$name-$pid.asok
    client reconnect stale = true
    debug client = 0/2
    fuse big writes = true
    mon host = [v2:134.87.15.61:3300/0,v1:134.87.15.61:6789/0] [v2:134.87.15.62:3300/0,v1:134.87.15.62:6789/0] [v2:134.87.15.63:3300/0,v1:134.87.15.63:6789/0]
    [client]
    quota = true
    ```
    <!-- markdownlint-enable MD031 -->
  * created `/etc/ceph/ceph.keyring` containing:
    <!-- markdownlint-disable MD031 -->
    ```text
    [client.SalishSeaCastCephFS-rw]
      key = <Access Key>
    ```
    <!-- markdownlint-enable MD031 -->
    where ``<Access Key>`` is from the `Share > Shares > Share Details: SalishSeaCast` page
  * set up `/cephfs` mount:
    <!-- markdownlint-disable MD031 -->
    ```bash
    sudo mkdir /cephfs
    sudo mount -t ceph :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 \
      /cephfs/ -o name=SalishSeaCastCephFS-rw
    sudo chown ubuntu:ubuntu /cephfs
    ```
    <!-- markdownlint-enable MD031 -->
  * added line to `/etc/fstab` to mount the CephFS storage when the VM boots:
    <!-- markdownlint-disable MD031 -->
    <!-- markdownlint-disable MD013 -->
    ```text
    :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 /cephfs/ ceph name=SalishSeaCastCephFS-rw,nofail 0 2
    ```
    <!-- markdownlint-enable MD013 -->
    <!-- markdownlint-enable MD031 -->
  * rebooted `nowcast0`
  * captured snapshot: `head-24.04-cb16-60gb-560-11dec26-cephfs`



#### Sat 12-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* token masking in `get_ocn_ctd` and `get_onc_twdp` didn't work
* `collect_river_data` for USGS rivers finished before `make_runoff_file` was launched
  * API key was not masked in log; manually masked it
  * restarted `manager` and `log_aggregator` to ensure that yesterday's logging config changes are loaded
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10


##### `arbutus` Migration

* `nowcast0`:
  * synced `/nemoShare/MEOPAR/` and `/cephfs/MEOPAR/`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /nemoShare/MEOPAR/
    rsync -rltv GEM2.5/ /cephfs/MEOPAR/GEM2.5/
    rsync -rltv LiveOcean/ /cephfs/MEOPAR/LiveOcean/
    rsync -rltv rivers/ /cephfs/MEOPAR/rivers/
    rsync -rltv sshNeahBay/ /cephfs/MEOPAR/sshNeahBay/
    rsync -rltv SalishSea/ /cephfs/MEOPAR/SalishSea/
    cd /nemoShare/MEOPAR/nowcast-sys
    rsync -rltv logs /cephfs/MEOPAR/nowcast-sys/
    rsync -rltv runs /cephfs/MEOPAR/nowcast-sys/
    rsync -rltv wwatch3-runs /cephfs/MEOPAR/nowcast-sys/
    rsync -rltv wwatch3-5.16 /cephfs/MEOPAR/nowcast-sys/
    ```
    <!-- markdownlint-enable MD031 -->
  * added purge jobs for `/cephfs/MEOPAR/SalishSea/` to crontab
* `nowcast1`:
  * upgraded OS packages
  * installed CephFS packages:
    `sudo apt install -y libcephfs2 python3-cephfs ceph-common python3-ceph-argparse`
  * created `/etc/ceph/ceph.conf` containing:
    <!-- markdownlint-disable MD031 -->
    ```text
    [global]
    admin socket = /var/run/ceph/$cluster-$name-$pid.asok
    client reconnect stale = true
    debug client = 0/2
    fuse big writes = true
    mon host = [v2:134.87.15.61:3300/0,v1:134.87.15.61:6789/0] [v2:134.87.15.62:3300/0,v1:134.87.15.62:6789/0] [v2:134.87.15.63:3300/0,v1:134.87.15.63:6789/0]
    [client]
    quota = true
    ```
    <!-- markdownlint-enable MD031 -->
  * created `/etc/ceph/ceph.keyring` containing:
    <!-- markdownlint-disable MD031 -->
    ```text
    [client.SalishSeaCastCephFS-rw]
    key = <Access Key>
    ```
    <!-- markdownlint-enable MD031 -->
    where ``<Access Key>`` is from the `Share > Shares > Share Details: SalishSeaCast` page
  * set up `/cephfs` mount:
    <!-- markdownlint-disable MD031 -->
    <!-- markdownlint-disable MD013 -->
    ```bash
    sudo mkdir /cephfs
    sudo mount -t ceph :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 /cephfs/ -o name=SalishSeaCastCephFS-rw
    sudo chown ubuntu:ubuntu /cephfs
    ```
    <!-- markdownlint-enable MD013 -->
    <!-- markdownlint-enable MD031 -->
  * added line to `/etc/fstab` to mount the CephFS storage when the VM boots:
    <!-- markdownlint-disable MD031 -->
    <!-- markdownlint-disable MD013 -->
    ```text
    :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 /cephfs/ ceph name=SalishSeaCastCephFS-rw,nofail 0 2
    ```
    <!-- markdownlint-enable MD013 -->
    <!-- markdownlint-enable MD031 -->
  * rebooted `nowcast1`
  * captured snapshot: `compute-24.04-cb16-60gb-560-12dec26-cephfs`
  * rebuild `nowcast[2-7]` and `wwatch[1-5]` to `compute-24.04-cb16-60gb-560-12dec26-cephfs` snapshot
    * after rebuilds, handled changed host key with:
      `ssh-keygen -f '/home/ubuntu/.ssh/known_hosts' -R '192.168.156.xxx'` for each host `xxx`



#### Sun 13-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* token masking in `get_ocn_ctd` and `get_onc_twdp` finally work
* `collect_river_data` for USGS rivers finished before `make_runoff_file` was launched
  * API key was finally masked in log
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `crop_gribs 12` was delayed until ~10:34 by 1 unprocessed file
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`
* dropped explicit `logging: publisher: loggers:` configs for `httpx`, `httpcore`, `requests` and `urllib3`
  libraries
  * restarted `manager` and `log_aggregator` to load logging config changes


##### NEMO-4.2

* NEMO
  * test build with no modules loaded and `arch/arch-GCC_TRILLIUM.env` containing:
    <!-- markdownlint-disable MD031 -->
    ```bash
    module load StdEnv/2023
    module load hdf5-mpi/1.14.2
    module load netcdf-mpi/4.9.2
    module load netcdf-fortran-mpi/4.6.1
    module load perl/5.36.1
    ```
    <!-- markdownlint-enable MD031 -->
  * clean and build a config based on `cfgs/GYRE_PISCES`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd NEMO
    XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -n MY_GYRE_PISCES clean_config
    XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r GYRE_PISCES -n MY_GYRE_PISCES
    ```
    <!-- markdownlint-enable MD031 -->
    * success; `makenemo` reported 83s
  * test build with arch files outside clone and symlinked into `arch/`
    * success
  * inspect `MY_GYRE_PISCES` created with `-r`
    * `WORK/` is full of symlinks to `src/`
    * cleaned config has only `cpp_MY_GYRE_PISCES.fcm` and `MY_SRC/`
  * can't build on compute node because compute nodes can't write to `$HOME`
* experimented with using `SalishSeaCmd`:
  * created `$HOME/NEMO-2027/my_gyre_pisces.yaml`
  * had to hack `SalishSeaCmd/salishsea_cmd/prepare` at line 145 to drop one `.parent` because `NEMO` repo
    has 1 less layer now
  * XIOS config files layout has changed; YAML file needs more flexibility



### Week 51

#### Mon 14-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### Miscellaneous

* emailed Henryk with details for new storage server setup:
  * name: `iktas`
  * 2 RAID 6 arrays of 6 drives each, named `production` and `research`
  * mount `/production/` and `/research/` initially on `skookum` only
* split work journal for the rest of the year because file length was making VSCode lag annoyingly
* Henryk installed `iktas` file server in the UDC


##### MoaceanParcels

* got Gemini web app to help fix broken docs links and clean up outdated page about Parcels kernels


##### SalishSeaNowcast

* committed addition of `URLMaskingFormatter` config in `logging: aggregator: formatters:`
* squash-merged PR#531 and deployed updated `main` to `skookum`
* manually updated Pixi lockfile from PR#534 to get everything except `metpx_sr3` to 3.4.0 which
  we don't want to use in production due to a default timeout setting


##### `arbutus` Migration

* `nowcast0`:
  * synced `/nemoShare/MEOPAR/` and `/cephfs/MEOPAR/`:
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd /nemoShare/MEOPAR/
    rsync -rltv GEM2.5/ /cephfs/MEOPAR/GEM2.5/
    rsync -rltv LiveOcean/ /cephfs/MEOPAR/LiveOcean/
    rsync -rltv rivers/ /cephfs/MEOPAR/rivers/
    rsync -rltv sshNeahBay/ /cephfs/MEOPAR/sshNeahBay/
    rsync -rltv SalishSea/ /cephfs/MEOPAR/SalishSea/
    cd /nemoShare/MEOPAR/nowcast-sys
    rsync -rltv logs /cephfs/MEOPAR/nowcast-sys/
    rsync -rltv runs /cephfs/MEOPAR/nowcast-sys/
    rsync -rltv wwatch3-runs /cephfs/MEOPAR/nowcast-sys/
    ```
    <!-- markdownlint-enable MD031 -->
* swapped CephFS storage for volume storage:
  * on `nowcast0`:
    * stopped NFS server
    * created `/media/shared-volume/` mount point
    * changed volume storage mount to `/media/shared-volume/`
    * changed CephFS storage mount to `/nemoShare`
  * on all other VMs:
    * unmounted `/nemoShare/`
    * changed CephFS storage mount to `/nemoShare/`
  <!-- markdownlint-disable MD031 -->
  <!-- markdownlint-disable MD013 -->
  ```bash
  sudo systemctl stop nfs-kernel-server.service
  sudo umount /nemoShare
  sudo mount /dev/vdc /media/shared-volume/
  sudo umount /cephfs
  sudo mount -t ceph :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 \
    /nemoShare/ -o name=SalishSeaCastCephFS-rw
  for n in {1..7}; do   echo nowcast${n};   ssh nowcast${n} "sudo umount /nemoShare"; done
  for n in {1..7}; do   echo nowcast${n};   ssh nowcast${n} "sudo umount /cephfs"; done
  for n in {1..7}; do   echo nowcast${n};   ssh nowcast${n} "sudo mount -t ceph :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 /nemoShare/ -o name=SalishSeaCastCephFS-rw"; done
  for n in {1..5}; do   echo wwatch${n};   ssh wwatch${n} "sudo umount /nemoShare"; done
  for n in {1..5}; do   echo wwatch${n};   ssh wwatch${n} "sudo umount /cephfs"; done
  for n in {1..5}; do   echo wwatch${n};   ssh wwatch${n} "sudo mount -t ceph :/volumes/_nogroup/1f5025c0-dd62-458c-ba02-d3afb33b40c6/efc05c66-82ea-4832-826c-6ffcc4c40bb7 /nemoShare/ -o name=SalishSeaCastCephFS-rw"; done
  ```
  <!-- markdownlint-enable MD013 -->
  <!-- markdownlint-enable MD031 -->


##### SalishSeaCmd

* manually updated Pixi lockfile from PR#172 to get everything except `Python` to 3.15 which
  we aren't ready for
* added `AGENTS.md`
* fixed pytest fixture decorator warnings



#### Tue 15-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `forecast2` runs failed:
  * `XIOS` failed to launch due to missing `libnetcdf.so`
  * rebuilt executable
  * run completed
  * `wwatch3` failed due to no currents file
  * `make_ww3_current_file` re-try stalled due to files that were created earlier
* `git` says that `tracers/west/bioOBC_full2_west.nc` has changed
  * bit flip during `rsync` from volume to CephFS storage?
  * `git restore ...`
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`
* added times from yesterday's NFS volume storage runs and today's CephFS storage runs to Google spreadsheet:
  * nowcast-blue: CephFS is 31s slower
  * nowcast-green: CephFS is 38s slower
  * forecast: CephFS is 32s slower
  * wwatch3-nowcast: CephFS is 103s slower


##### NEMO-4.2

* NEMO
  * experimented with `makenemo -e` for config outside of NEMO clone:
    * cleaned `MY_GYRE_PISCES` config, rsync-ed it to `NEMO-2027/` (beside NEMO clone),
      removed it from inside NEMO clone with `makenemo ... clean_config`, then tried build with `-e`
      <!-- markdownlint-disable MD031 -->
      ```bash
      XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r GYRE_PISCES -n MY_GYRE_PISCES clean
      rsync -rltv cfgs/MY_GYRE_PISCES ../
      XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -n MY_GYRE_PISCES clean_config
      XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r GYRE_PISCES -e ~/NEMO-2027/MY_GYRE_PISCES/ -j8
      ```
      <!-- markdownlint-enable MD031 -->
      * got a build in `NEMO/cfgs/GYRE_PISCES/`
        * don't really understand what `-e` did
          * option help says "Path for alter patch location (default: 'MY_SRC' in configuration folder)"
            * maybe that means use the `-e` path to populate the `MY_SRC/` of the config being built
    * cleaned `GYRE_PISCES` then tried named config build with `-e`:
      <!-- markdownlint-disable MD031 -->
      <!-- markdownlint-disable MD013 -->
      ```bash
      XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r GYRE_PISCES -n GYRE_PISCES clean
      XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r GYRE_PISCES -e ~/NEMO-2027/MY_GYRE_PISCES/ -n TEST_EXT_GYRE_PISCES -j8
      ```
      <!-- markdownlint-enable MD013 -->
      <!-- markdownlint-enable MD031 -->
      * got a build in `NEMO/cfgs/TEST_EXT_GYRE_PISCES/`
    * note that there is also `-t`:
      * "Path for alter build location (default: 'BLD' in configuration folder)"
  * back to experimenting with hacked `SalishSeaCmd`:
    * created GitHub PAT
  * checked Michael's `gitlab.com/FA12/` org and didn't find any evident SS500_42/MY_SRC/ repo



#### Wed 16-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `log_aggregator` restarted at ~03:04
* `manager` restarted at ~03:12
  * failed to restart at least twice before stabilizing at ~03:15
  * problem seems to have been trying to index into `None` checklist
* no log rotation
* `manager` restarted at ~08:34 after `collect_weather 12 2.5km`
  * tried to index into `None` checklist
  * lots of workers hung waiting for responses from `manager` and automation is stopped
  * recovery at ~08:44:
    <!-- markdownlint-disable MD031 -->
    ```bash
    # kill hung workers
      # collect_weather 12 2.5km
      # crop_gribs 12
      # make_plots nemo forecast2 publish
      # make_surface_current_tiles forecast2
      # ping_erddap wwatch3-forecast
    # in tmux session:
    collect_weather 18 2.5km &
    crop_gribs 18 &
    make_turbidity_file
    collect_NeahBay_ssh 06
      # failed due to index into `None` checklist
    rm ../logs/nowcast/nowcast_checklist.yaml  # empty
    supervisorctl restart manager  # run with empty checklist
    download_live_ocean
      # trigger upload_forcing too soon; automation stopped again
    collect_river_data USGS SkagitMountVernon 2026-12-15
    collect_river_data USGS SnohomishMonroe 2026-12-15
    collect_river_data USGS NisquallyMcKenna 2026-12-15
    collect_river_data USGS GreenwaterGreenwater 2026-12-15
    make_runoff_file v202108
    grib_to_netcdf nowcast+
    upload_forcing arbutus
    upload_forcing optimum
    upload_forcing robot.nibi
    ```
    <!-- markdownlint-enable MD031 -->
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`
* `make_averaged_dataset` workers failed due to version mismatches in `dask` cluster on `salish`
  * both scheduler and workers raised bus errors!!!
  * `dask=2026.11.0` insists that it needs `h5py` in the env
    * installed that on `skookum` and `salish`
    * restarted scheduler and workers
    * manually ran `make_averaged_dataset` workers


##### NEMO-4.2

* uploaded apr2017 forcing files to `trillium` for Susan:
  <!-- markdownlint-disable MD031 -->
  ```bash
    cd /results/forcing/atmospheric/GEM2.5/operational/
    time rsync -rLtv ops_y2017m04*.nc \
      trillium-dtn1:/project/def-allen/SalishSea/forcing/atmospheric/GEM2.5/operational/
    cd /results/forcing/LiveOcean/boundary_conditions/
    time rsync -rLtv LiveOcean_v201905_y2017m04*.nc \
      trillium-dtn1:/project/def-allen/SalishSea/forcing/LiveOcean/boundary_conditions/
    cd /results/forcing/sshNeahBay/obs/
    time rsync -rLtv ssh_y2017m04*.nc \
      trillium-dtn1:/project/def-allen/SalishSea/forcing/sshNeahBay/obs/
  ```
  <!-- markdownlint-enable MD031 -->
* NEMO:
  <!-- markdownlint-disable MD031 -->
  ```bash
  pixi run -m ~/MEOPAR/SalishSeaCmd salishsea run test_ext_gyre_pisces.yaml \
    ~/links/scratch/test_ext_gyre_pisces --no-submit --debug
  pushd test_ext_gyre_pisces_2026-12-16T135440.881673-0500/
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/axis_def_nemo.xml ./
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/context_nemo.xml ./
  mv domain_def.xml domain_def_nemo.xml
  mv field_def.xml field_def_nemo-oce.xml
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/field_def_nemo-pisces.xml ./
  mv file_def.xml file_def_nemo.xml
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/grid_def_nemo.xml ./
  # edit namelist_cfg
  &namrun
  nn_wxios = 1      !  use XIOS to write restart file 0 - no, 1 - single file output, 2 - multiple file output
  &namdom
  ln_meshmask = .false.  !  =T create a mesh file

  ```
  <!-- markdownlint-enable MD031 -->
* interrupted by Alliance auth failure issue


##### SalishSeaCmd

* changed `_prepare._record_vcs_revisions()` to walk up the
  `nemo_config_config` path to find the NEMO repo Git root
  * should work for both `NEMO-3.6-code` and `NEMO>=4` clones
  * PR#178
  * used Gemini Nemo in `agy` on `gcloud`
* improved `AGENTS.md` to allow agents to commit automatically but require permission for pushes, PRs
  and worktree cleanups


#### gcloud-tools

* added instructions for `gh auth login` with `GH_TOKEN` envvar
* added instructions from `agy` `/learn` re: `gh auth`



#### Thu 17-Dec-2026

Worked at ESB for the last time in 2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* insufficient Fraser River turbidity obs for `make_turbidity_file` to succeed
  * last webpage update was 9dec 14:10
* `upload_forcing robot.nibi nowcast+` failed due to Alliance auth issue
  * re-ran manually at ~10:35
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### Miscellaneous

* MOAD group mtg; see whiteboard
  * Raisha's final mtg as a paid Research Associate; she is moving to Honorary


##### NEMO-4.2

* resumed yesterday's interrupted NEMO tests:
  <!-- markdownlint-disable MD031 -->
  ```bash
  pixi run -m ~/MEOPAR/SalishSeaCmd salishsea run test_ext_gyre_pisces.yaml \
    ~/links/scratch/test_ext_gyre_pisces --no-submit --debug
  pushd ~/links/scratch/test_ext_gyre_pisces_2026-12-16T135440.881673-0500/
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/axis_def_nemo.xml ./
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/context_nemo.xml ./
  mv domain_def.xml domain_def_nemo.xml
  mv field_def.xml field_def_nemo-oce.xml
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/field_def_nemo-pisces.xml ./
  mv file_def.xml file_def_nemo.xml
  cp ~/NEMO-2027/NEMO/cfgs/GYRE_PISCES/EXPREF/grid_def_nemo.xml ./
  # edit namelist_cfg
  &namrun
  nn_wxios = 1      !  use XIOS to write restart file 0 - no, 1 - single file output, 2 - multiple file output
  &namdom
  ln_meshmask = .false.  !  =T create a mesh file
  &nammpp
  ln_listonly =  .true.   !  do nothing else than listing the best domain decompositions (with land domains suppression)
  !                       !  if T: the largest number of cores tested is defined by max(mppsize, jpni*jpnj)
  jpni        =   0       !  number of processors following i (set automatically if < 1), see also ln_listonly = T
  jpnj        =   0       !  number of processors following j (set automatically if < 1), see also ln_listonly = T
  # `salishsea run` set `using_server` to `true`
  # edit file_def_nemo.xml
  <file_definition type="one_file" name="@expname@_@freq@_@startdate@_@enddate@" sync_freq="10d" min_digits="4">
  ```
  <!-- markdownlint-enable MD031 -->
  * start `debugjob`, load modules, and run to get list of best domain decompositions
    <!-- markdownlint-disable MD031 -->
    ```bash
    debugjob
    # ...
    module load StdEnv/2023
    module load gcc/12.3
    module load netcdf-fortran-mpi/4.6.1
    mpirun -n 191 nemo.exe : -n 1 xios_server.exe
    ```
    <!-- markdownlint-enable MD031 -->
    * `ocean.output` ends with list of decompositions; choose 176 cores
    * changed to `ln_listonly =  .false.`
    * `mpirun -n 176 nemo.exe : -n 1 xios_server.exe`
      * 54s
      * stdout from XIOS includes "Performance report : Whole time from XIOS init and finalize: 53.1281 s"
    * `mpirun -n 176 nemo.exe : -n 2 xios_server.exe`
      * 5m23s !!!!
* test SalishSeaCmd PR#178:
  <!-- markdownlint-disable MD031 -->
  ```bash
  git restore salishsea_cmd/prepare.py
  git pull --rebase
  git switch fix/find-nemo-git-repo-root
  pixi run -m ~/MEOPAR/SalishSeaCmd salishsea run ~/NEMO-2027/test_ext_gyre_pisces.yaml ~/links/scratch/ \
    --no-submit --debug
  ```
  <!-- markdownlint-enable MD031 -->
  * worked as expected
* tried build the `namelist_cfg` and `file_def_nemo.xml` in `MY_GYRE_PISCES/EXPREF/`
  * `cfgs/TEST_EXT_GYRE_PISCES/EXP00/` got files from `cfgs/GYRE_PISCES/EXPREF/`
* tried build the `namelist_cfg` and `file_def_nemo.xml` in `MY_GYRE_PISCES/EXP00/`
  * `cfgs/TEST_EXT_GYRE_PISCES/EXP00/` got files from `cfgs/GYRE_PISCES/ EXPREF/`


##### SalishSeaCmd

* squash-merged PR#178 re: finding NEMO Git roots



#### Fri 18-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* Fraser River turbidity obs resumed before 09:10 on 17dec
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### Miscellaneous

* updated PyCharm to 2026.3.2 on `khawla`


##### SalishSeaCmd

* started to look a adding support for `NEMO=4.2`
  * realized that `prepare` just provides customization of VCS recording; schema changes have to be done in `NEMO-Cmd`
* used `agy` to drop support for Mercurial VCS recording; PR#180 - squash-merged


##### NEMO-Cmd

* shelved Python 3.15 and lazy import work
* added `AGENTS.md` file:
  * pinned Python <3.15.0a1
  * added `gh` as dev dependency
  * added `lint`, `pytest` and `check` (= `lint` + `pytest`) dev tasks
  * added `.worktrees/` to `.gitignore`
  * copied and adapted `SalishSeaCmd/AGENTS.md`
* started using `agy` to drop support for Mercurial VCS recording
  * `agy --conversation=7167f0f8-ae34-4bb8-ae5f-d8e29377d868`



#### Sat 19-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### NEMO-Cmd

* continued using `agy` to drop support for Mercurial VCS recording; PR#186 - squash-merged
  * `/learn` improved `GEMINI.md` and `AGENTS.md`
    * updated `AGENTS.md` to run `sphinx linkcheck` when docs or public docstrings are changed


##### gcloud-tools

* updated `GEMINI.md` with changes re: writing artifacts for `/plan` and `/learn` and finding Pixi executable



#### Sun 20-Dec-2026

##### SalishSeaCast

* no events on Sentry since 15dec
* `get_onc_ferry TWDP` failed with a 400 error
* `crop_gribs 12` was delayed until ~10:36 by 1 unprocessed file
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### Miscellaneous

* tested UBC proxy jump to characterize `skookum` failure:
  <!-- markdownlint-disable MD031 -->
  ```bash
  $ ssh skookum
  Connection closed by UNKNOWN port 65535
  ```
  <!-- markdownlint-enable MD031 -->
  * `salish` and `smelt` work, so suspect that `skookum` is not registered
* used Gemini to draft 2026 performance review work summary


##### NEMO-Cmd

* used `agy` to change default for `--queue-job-cmd` from `qsub` to `sbatch`; PR#188 - squash-merged
  * `/learn` improved `AGENTS.md`; PR#189 - squash-merged
    * streamlined PR merge and cleanup steps



### Week 52

#### Mon 21-Dec-2026

##### SalishSeaCast

* no events on Sentry since 15dec
  * traced with the help of the agent on sentry.io to a change in `sentry-sdk>3.*` that requires
    explicit inclusion of `LoggingIntegration()` in `sentry_sdk.init()`
* `get_onc_ferry TWDP` failed with a 400 error
* `collect_river_data` failed for Snohomish and Nisqually rivers
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### NEMO_Nowcast

* fixed no sentry event logging to sentry.io issue; PR#129 - squash-merged:
  * upgraded `sentry-sdk` to 3.1.0
  * added `integrations=[LoggingIntegration(...)]` to `sentry_sdk.init()` calls
  * had Gemini Neon in Air update the unit tests


##### NEMO-Cmd

* explored migration to `ruff` in an `agy` session
  * dry-run of `ruff format` found 2 minor changes (line joins)
  * dry-run of `ruff check` with `E,F,I,UP,B` rules found 53 issues:
    * 16 were line length > 88; ignorable with `ignore = ["E501"]`
    * 22 were auto-fixable
  * recommendation from Gemini:
    * "For occasional one-off commands (like ruff rule B904 to read a rule's docs, or trying out new rules),
      you can still run pixi exec --spec ruff ruff ... without needing ruff in pyproject.toml —
      unless you also want ruff installed in the dev environment for PyCharm's Ruff plugin."
  * had Gemini do the migration; PR#190 - squash-merged
* replaced `run._td2hms()` with `api.td2hms()` to eliminate duplicated code; PR#191 - squash-merged
* updated hard-coded 32 core/node to 192 cores for new Alliance clusters; PR#192 -


##### SalishSeaNowcast

* updated `NEMO_Nowcast` re: `sentry-sdk>3.*`
* fixed broken link re: HRDPS model open data page; PR#539 - squash-merged
* deployed to `skookum` and restarted `message_broker`, `manager`, and `log_aggregator`
  * confirmed that Sentry logging resumed working on 22dec


##### Miscellaneous

* created EOAS IT ticket re: failing access to `skookum` via UBC ssh proxy:
  * `Connection closed by UNKNOWN port 65535` suggests that `skookum` is not registered with the service


##### NEMO-4.2

* email conversation with Michael about keys and `My_SRC/` for SS500:
  * only `key_xios` presently, probably `key_qco` in the future
  * minimal `MY_SRC/` files
  * namelists do everything!!



#### Tue 22-Dec-2026

##### SalishSeaCast

* Sentry event logging resumed working
  * `make_runoff_file` failure for USGS rivers due to no data attempt are merged on web page
* `get_onc_ferry TWDP` failed with a 400 error

* `collect_river_data` failed for Snohomish and Nisqually rivers
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`

* **TODO**
  * test `collect_river_data USGS ...` at forecast2 time to see if service change affected obs availability


##### NEMO-Cmd

* released v26.3


##### SalishSeaCmd

* updated `NEMO-Cmd` re: yesterday's work and release of v26.3
* drop `python-hglib` dependency


##### Atlantis-Cmd

* updated `NEMO-Cmd` re: yesterday's work and release of v26.3
* drop `python-hglib` dependency
* **TODO**
  * fix breakage in test suite due to removal of `hg` support


##### Dependency Updates

* Squash-merged `dependabot` PRs to update `setup-pixi` to 0.11.4 re: feature, deps & docs updates:
  * AtlantisCmd


##### NEMO-4.2

* concluded that we don't have all the files necessary to run SS500 as a test case, only use it as guidance
* started working on building/running `NEMO/tools/DOMAINcfg` tool to create `domain.cfg.nc` for `SalishSeaCast` configs:
  * NEMO-4.2 book pg numbered 271 (287 PDF) says that DOMAINcfg is a wrapper for the DOM modules from NEMO-3.6
    * take that very literally!!
    <!-- markdownlint-disable MD031 -->
    ```bash
    cd NEMO/tools/DOMAINcfg
    source ../arch/arch-GCC_TRILLIUM.env  # maketools doesn't support .env files to auto load modules
    XIOS_HOME=$HOME/NEMO-2027/XIOS ./maketools -m GCC_TRILLIUM -n DOMAINcfg -j8  # XIOS_HOME req'd due to ref in arch-GCC_TRILLIUM.fcm
    # make_domain_cfg.exe is built with MPI even though it runs on 1 core
    # to run on trillium we have to be on /scratch/
    mkdir ~/links/scratch/DOMAINcfg/
    cd ~/links/scratch/DOMAINcfg/
    ln -s ~/NEMO-2027/NEMO/tools/DOMAINcfg/make_domain_cfg.exe
    ln -s ~/NEMO-2027/NEMO/tools/DOMAINcfg/dom_doc.exe
    ln -s ~/NEMO-2027/NEMO/tools/DOMAINcfg/namelist_ref
    cp ~/NEMO-2027/NEMO/tools/DOMAINcfg/namelist_cfg ./
    debugjob  # on trillium to get a compute node
    cd ~/links/scratch/DOMAINcfg/
    source ~/NEMO-2027/NEMO/arch/arch-GCC_TRILLIUM.env
    mpirun -n 1 ./make_domain_cfg.exe
      # expected failure due to file not found; inspect ocean.output
    # edit namelist_cfg re: namelist_ref and `SS-run-sets/v202111/nowcast-green/namelist.domain`
    # successful run after several edit/run iterations
    mpirun -n 1 ./make_domain_cfg.exe
    ls -l domain_cfg.nc
    -rw-r----- 1 dlatorne dlatorne  873107180 Dec 22 16:58 domain_cfg.nc
    ./dom_doc.exe -n namelist_cfg -d domain_cfg.nc  # adds namelist_cfg to file
    ls -l domain_cfg.nc
    -rw-r----- 1 dlatorne dlatorne 873120028 Dec 22 16:59 domain_cfg.nc  # 833M
    ```
    <!-- markdownlint-enable MD031 -->
  * re-ran with Susan's latest bathymetry: `bathymetry_2027can_iac1_nb.nc`



#### Wed 23-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* storm surge alert from preliminary run
  * 5.44m at Point Atkinson at 07:45 24dec with 6 km/hr SSW wind
* storm surge alert from forecast run
  * 5.37m at Point Atkinson at 07:45 24dec with 5 km/hr SSW wind
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### SalishSeaNowcast

* added `collect_river_data USGS ...` loop after 06Z weather collection to see if rivers service change
  affected obs availability
  * restarted `manager` to load updated `next_workers` module


##### NEMO-4.2

* grepped `key_qco`:
  * comments say "Quasi-Eulerian vertical coordinate"
  * lots of instances of `#  if defined key_qco   ||   defined key_linssh`
* created external config:
  * `~/NEMO-2027/SalishSeaCast_Blue/` containing:
    *
* created new config:
  <!-- markdownlint-disable MD031 -->
  ```bash
  XIOS_HOME=$HOME/NEMO-2027/XIOS ./makenemo -m GCC_TRILLIUM -r AMM12 -e ~/NEMO-2027/SalishSeaCast_Blue/ -n SalishSeaCast_Blue -j8
  # removed `key_diainstant` and `key_qco`
  ./makenemo -r AMM12 -n SalishSeaCast_Blue del_key 'key_diainstant'
  ./makenemo -r AMM12 -n SalishSeaCast_Blue del_key 'key_qco'
  ```
  <!-- markdownlint-enable MD031 -->
  * copied `cfgs/SalishSeaCast_Blue/cpp_SalishSeaCast_Blue.fcm` to `~/NEMO-2027/SalishSeaCast_Blue/`
  * removed `SalishSeaCast_Blue` config with `makenemo ... clean_config`
    * recreating it confirmed that ccp keys files comes from ref config, not external ☹️
  * cleaned config, then copied `~/NEMO-2027/SalishSeaCast_Blue/cpp_SalishSeaCast_Blue.fcm` into it
    * build confirmed that cpp key file doesn't get overwritten
  * copied `cfgs/SalishSeaCast_Blue/EXP00/` to `SalishSeaCast_Blue/EXPREF/` and corrected paths of symlinks into `cfgs/SHARED/`
  * worked on `namelist_cfg` based on `namelist_ref`, SS500 namelist_cfg` and NEMO-3.6 namelist segments
  * used `forcing:` section in `SalishSeaCast_Blue.yaml` to hack in symlinks for new NEMO-4.2 files:
    * `init_ts.nc`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/SalishSea_12042000_initial.nc`
    * `domain_cfg.nc`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/domain_cfg.nc`
    * `axis_def_nemo.xml`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/axis_def_nemo.xml`
    * `context_nemo.xml`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/context_nemo.xml`
    * `domain_def_nemo.xml`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/domain_def_nemo.xml`
    * `field_def_nemo-oce.xml`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/field_def_nemo-oce.xml`
    * `file_def_nemo-oce.xml`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/file_def_nemo-oce.xml`
    * `grid_def_nemo.xml`: `$HOME/NEMO-2027/SalishSeaCast_Blue/EXPREF/grid_def_nemo.xml`



#### Thu 24-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `upload_forcing robot.nibi` failed due to holiday security shutdown
* storm surge alert from preliminary run
  * 5.33m at Point Atkinson at 08:25 25dec with 6 km/hr SSW wind
* storm surge alert from forecast run
  * 5.37m at Point Atkinson at 08:25 24dec with 5 km/hr S wind
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`
  * may be because hard-coded URL in `salishsea_tools.stormtools.get_EC_observations()` has changed to
    https://climate.weather.gc.ca/climate_data/hourly_data_e.html
    * possible parameter changes too


##### SalishSeaNowcast

* added `collect_river_data USGS ...` loop after 06Z weather collection to see if rivers service change
  affected obs availability
  * re-try because yesterday's attempt was bugged
  * restarted `manager` to load updated `next_workers` module


##### NEMO-4.2

* fixed a typo in `SalishSeaCast_Blue.yaml` and got a successful `ln_listonly = .true.` run on `trillium`:
  * `salishsea run` edits to `nammpp` have to be undone:
    * `jpni` and `jpnj` get values from `mpi decomposition:` but we want them to be `0`
    * `jpnij`(?) pproduct gets added but it is now invalid
  * largest domain decomposition that will fit on 191 cores is 186
* tried an expected fail run with `ln_listonly = .false.` and `mpirun -n 186 ...`:
  * failed in `namtsd` - adjusted indentation, deleted renamed `ln_tsd_tradmp`
  * also had `ln_linssh = .true.` - fixed
* next test:
  * failed because no `sbc` option is chosen
    * there appears to no longer be an analytical surface forcing option
    * Susan discovered `ln_usr = .true.` in `GYRE_PISCES` config
* next test:
  * failed in `bdy_init` because we haven't disabled lateral boundaries - fixed
* next test:
  * failed with core dump and no useful information in `ocean.output`

* **TODO:**
  * set zero surface forcing:
    <!-- markdownlint-disable MD031 -->
    ```fortran
    ! in usrdef_sbc.F90
    line 140, set emp(ji, jj) = 0.0_wp
    line 142, set qns(ji, jj) = 0.0_wp
    line 166, set ztau = 0.0_wp
    ```
    <!-- markdownlint-enable MD031 -->



#### Fri 25-Dec-2026

**Statutory Holiday** - Christmas Day

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `upload_forcing robot.nibi` failed due to holiday security shutdown
* storm surge alert from preliminary run
  * 5.39m at Point Atkinson at 09:15 26dec with 6 km/hr NE wind
* storm surge alert from forecast run
  * 5.40m at Point Atkinson at 09:05 26dec with 6 km/hr NE wind
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### SalishSeaNowcast

* added `collect_river_data USGS ...` loop after 06Z weather collection to see if rivers service change
  affected obs availability
  * re-try because yesterday's attempt was bugged
  * restarted `manager` to load updated `next_workers` module
  * **TODO**
    * if the test works:
      * clean up duplicates
      * remove`collect_river_data USGS ...` loop after 12Z weather collection


##### AtlantisCmd

* updated min supported Python version to 3.14 - missed during migration to Pixi
* finished removal of Mercurial VCS recording support
* released v26.2



#### Sat 26-Dec-2026

**Statutory Holiday** - Boxing Day

##### SalishSeaCast

* `collect_river_data USGS ...` loop after 06Z weather collection failed despite rivers service change
* `get_onc_ferry TWDP` failed with a 400 error
* `upload_forcing robot.nibi` failed due to holiday security shutdown
* storm surge alert from preliminary run
  * 5.31m at Point Atkinson at 09:45 26dec with 7 km/hr SSW wind
* storm surge alert from forecast run
  * 5.31m at Point Atkinson at 09:45 26dec with 9 km/hr SSW wind
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`


##### SalishSeaNowcast

* removed test of `collect_river_data USGS ...` loop after 06Z weather collection to see if rivers service change
  affected obs availability
  * restarted `manager` to load updated `next_workers` module


##### SalishSeaCmd

* released v26.2



#### Sun 27-Dec-2026

##### SalishSeaCast

* `get_onc_ferry TWDP` failed with a 400 error
* `upload_forcing robot.nibi` failed due to holiday security shutdown
* storm surge alert from preliminary run
  * 5.41m at Point Atkinson at 10:25 28dec with 6 km/hr ENE wind
* storm surge alert from forecast run
  * 5.42m at Point Atkinson at 10:25 26dec with 5 km/hr ENE wind
* `make_plots nemo nowcast comparison` failed in `stormtools.get_EC_observations()`





##### 2026 Year-end Package releases

* NEMO-Cmd - done 22dec26
* AtlantisCmd - done 25dec26
* SalishSeaCmd - done 26dec26

* Reshapr
* SOG-Bloomcast-Ensemble
* NEMO_Nowcast
* SalishSeaNowcast
* moad_tools
* salishsea-site
* tools/SalishSeaTools
* MoaceanParcels ??




##### SalishSeaCast TODO

* 4jan: backfill `upload_forcing robot-nibi` since 24dec re: holiday security shutdown
* delete `/SalishSeaCast/nowcast-env` from `skookum`





##### salishsea-site TODO

* fixed no sentry event logging to sentry.io issue:
  * upgraded `sentry-sdk` to 3.1.0
  * added `integrations=[LoggingIntegration(...)]` to `sentry_sdk.init()` calls
  * had Gemini Neon in Air update the unit tests
* fix warnings from test suite
* update https://salishsea.eos.ubc.ca/nemo/ page
  * Project Team list
    * people
    * King County funding
  * maybe Evaluation section
* SMELT link in nav bar has no target




##### NEMO-Cmd TODO

* adapt the accept number of cores for NEMO-4.2 vs. MPI composition for NEMO-3.6
  * for NEMO-4.2, skip `prepare.set_mpi_decomposition()` to leave `nammpp` namelist with `jpni = jpnj = 0`
    and `jpnij` not in namelist
  * document feature in both `NEMO-Cmd` and `SalishSeaCmd`




##### SalishSeaCmd TODO

* migrate from `black` to `ruff`
* drop `PBS -l mem` directive for `salish`
* update scaling tests on `narval` with `StdEnv/2023`
  * 100 Gb/s InfiniBand Mellanox HDR interconnect
  * Lustre file system
  * cpus: AMD EPYC 7532 (Zen 2) @ 2.40 GHz, 256M cache L3
* consider removing attached xios server feature
* consider removing separate deflate job feature
* change `orcinus` to use `slurm`
* drop support for `optimum`
* consider removing support for PBS/TORQUE scheduler



##### Atlantis-Cmd TODO

* migrate from `black` to `ruff`



##### NEMO_Nowcast TODO

* clean up `config.rst` to put `URLMaskingFormatter` config back in `logging: aggregator:` with
  note about putting it in `logging: publisher:` too for remote workers
* update `message_broker` re: `zmq.device(zmq.QUEUE, workers_socket, manager_socket)` to `zmq.proxy()`


* TODO:
  * storm surge and waves pages times are showing MST rather than PCT
  * residual in text doesn't match value on graph


##### `arbutus` Migration

* TODO:
  * test read-only CephFS mounts on compute nodes
  * update VMs to 26.04



##### `.readthedocs.yaml` updates

* change `build.os` to `ubuntu-26.04`:
  * SalishSeaNowcast
    * wants to upgrade to `metpx-sr3=3.4.0` which has a timeout issue I don't want to deal with
      that is supposed to be resolved in the next released
    **TODO**
      * review other upgrades to do manually
  * tools
    * uses `mambaforge-23.11`
    * delay until after packing upgrade and Pixi migration
  * ECget - started 3dec26 in PR#61
    * readthedocs build of PR#61 failed; maybe due to `mambaforge-23.11`
    * delay until after packaging upgrade and Pixi migration



##### NEMO-4.2

* TODO:
  * copy production 01jan24 and 27aug25 to 04sep26 to `cas7_t1_x11ab/boundary_conditions/`
    * update READMEs
    * rsync to `nibi` and `rorqual`
    * set up and rsync to `arbutus`
    * change `SalishSeaNowcast` to use `cas7_t1_x11ab/`





##### tools TODO

* drop `nc_tools._notebook_hg_url()`, `nc_tools._nc_file_hg_url()`, and `hg_commands.py` module




##### 2x resolution SalishSeaCastWIP

* continued work on 2xrez processing and verification notebooks:
  * TODO: confirm that speed-up of the lons/lats hover text array calculation from the PyCharm AI Assistant
    is correct in terms of lon/lat pairs on rotated grid



##### SalishSeaNowcast TODO

* monitor https://github.com/TEOS-10/GSW-Python/issues/304 re:
  <!-- markdownlint-disable MD031 -->
  ```python-traceback
  /SalishSeaCast/SalishSeaNowcast/.pixi/envs/default/lib/python3.14/site-packages/gsw/_wrapped_ufuncs.py:7511:
    UserWarning: 'where' used without 'out', expect uninitialized memory in output. If this is intentional, use out=None.
    return _gsw_ufuncs.sr_from_sp(SP, **kwargs)
  /SalishSeaCast/SalishSeaNowcast/.pixi/envs/default/lib/python3.14/site-packages/gsw/_wrapped_ufuncs.py:1054:
    UserWarning: 'where' used without 'out', expect uninitialized memory in output. If this is intentional, use out=None.
    return _gsw_ufuncs.ct_from_pt(SA, pt, **kwargs)
  /SalishSeaCast/SalishSeaNowcast/.pixi/envs/default/lib/python3.14/site-packages/gsw/_wrapped_ufuncs.py:6133:
    UserWarning: 'where' used without 'out', expect uninitialized memory in output. If this is intentional, use out=None.
    return _gsw_ufuncs.sigma0(SA, CT, **kwargs)
  ```
  <!-- markdownlint-enable MD031 -->
  that arise from `make_live_ocean_files`
  * WIP, should be fixed in the next release, presently using 3.6.23
* is there a way to access `tools/bathymetry/thalweg_working.txt` without having a clone of `tools`
  beside the clone of `SalishSeaNowcast`?
* figure out how to use `paramiko=5.0.0`
* add O2 to ONC CTD obs collection
  * backfill to make ERDDAP consistent
* fix indentation of production deployments evolutions description paragraphs
* test line numbers in example fig module code-block; see note below it
* `UserWarning`: no explicit representation of timezones available for np.datetime64
  from `figures/comparison/sandheads_winds.py:119` and `figures/comparison/sandheads_winds.py:127`
* `make_turbidity_file._writeTFile()` has `dimTemplate="/results/forcing/rivers/RLonFraCElse_y2016m01d23.nc"`
  hard coded and uses `netCDF4.Dataset()` to create the output turbidity dataset
* add `download_results` to copy `nowcast-green` results from `arbutus` to `nibi`
  * add a version of `make_averaged_dataset` that runs as a queued job on `nibi`
  * add a `watch_make_averaged_dataset` workers that monitors `squeue` on `nibi`
    * like `watch_NEMO_agrif` or `watch_NEMO_hindcast`
  * change `archive_tarball` to run as a queued job on `nibi`
    * add a `watch_archive_tarball` worker that monitors `squeue` on `nibi`
* change config to drop forcing uploads to `optimum`
* change automation workflow to run nowcast-green in place of nowcast-blue
  * add output of 10min avg tide gauge station files
* change download_weather to gather only files missed by collect_weather so that it can
  work with crop_gribs monitoring incoming files
  * check for presence of files before downloading them; skip if present
* think about changing to use `AsyncSSH` instead of `paramiko` for operations on remote hosts




##### moad_tools TODO

* test with `pandas>=3.0.0`






##### MOAD/docs TODO

* add `pixi config set --global cache.repodata /tmp/pixi-cache-$USER/repodata` to Pixi setup on
  HPC clusters
* comments from Becca in Slack DM after her us of the docs to set up on `fir`
* add docs section re: `pixi add`, `pixi import -e ... -f ...`, and maybe
  `pixi workspace environment add`
  * add section about `pixi add` for pkgs like `SalishSeaTools` and `moad_tools`
* drop or isolate "on your laptop" instructions in several places
  * analysis repo creation - done
* plan for updates re: Pixi replacing `conda/mamba`
  * `getting_started.rst` - done
    * change "Install Miniforge" to "Install Pixi" - done
  * Alliance setup in `alliance-computing.rst` - done
  * lots in `conda_pkg_env_mgr.rst` - replaced with `pixi_pkg_env_mgr.rst`
    * maybe move `conda_pkg_env_mgr.rst` to `zzz_archival_docs/` and replace with new Pixi section - done
  * lots in `analysis-repo.rst`
    * maybe not until after `cookiecutter-analysis-repo` is migrated - done
  * `jupyter.rst`
  * `sphinx_docs.rst`
  * `vscode.rst`
    * add Python Environments extension - included in Python extension bundle
    * add Pixi Code extension - done
    * Fortran language server setup
  * lots in `pkg_structure.rst`



##### erddap-datasets TODO

* publish day-avg datasets:
  * physics
  * biology
  * chemistry
  * PAR & turbidity



##### SalishSeaCast/docs TODO

* fix broken or forbidden links:
  * emacs rst mode
  * `stormtools` module anchor on rtd
  * many nbviewer rate limits
* update XIOS forge.ipsl.fr addresses to https://gitlab.in2p3.fr/ipsl/projets/xios-projects/xios
* planned updates re: Pixi replacing `conda/mamba`
  * `netcdf4.rst`
    * change mention of Anaconda
  * `salish.rst`
    * update like `nibi.rst`
    * delete section about `stdout` and `stderr` because they are for PBS/TORQUE that we no longer use
  * `results_server/index.rst`
    * drop SalishSeaNowcast production deployment stuff
  * `anaconda_python.rst`
    * points to `conda` docs in MOAD/docs
    * update re: Pixi
  * `emacs_config.rst`
    * update mention of `$HOME/anaconda/bin`
  * `work_env/index.rst`
    * `anaconda_python`
    * `python3_conda_environment`
  * `python3_conda_environment.rst`
    * maybe delete because everything is Python 3 now
  * `work_env/salishsea_pkgs.rst`
    * directed at work for not running model; e.g. sprints; think about context
    * update like `nibi.rst`





##### Reshapr TODO

* update to allow `pandas>=3.0.0`
* update "Iona wastewater discharge analysis" example docs:
  * remove requirement for multi-day run results to be split; we can handle month-long files now
  * change note about `split-results` to use `salishsea split-results` instead of nowcast worker
* Reshapr didn't recognize persistent dask cluster for Susan and gave misleading error message
  * suspect Reshapr exception type bug due to change in dask
* exclude test that often times out on GHA
* consider accepting `dask cluster: nibi_cluster` in extraction YAML (i.e. no extension necessary)
* `reshapr info` should handle user supplied path/file specs for cluster descriptions and model profiles
  * presence of a path element (relative or absolute) triggers file reading from somewhere other than
    in the Reshapr package directories
  * this works now for absolute paths of model profiles
  * improve `--help` information to reflect that
  * provide helpful suggestions instead of a traceback
* maybe `reshapr info` should be able to discover cluster descriptions and model profiles in the pwd
  by checking YAML files for characteristic keys
  * maybe `number of workers` for clusters and  `chunk size` for model profiles




##### SalishSeaTools TODO

* update to allow `pandas>=3.0.0`
* move `sqlalchemy` import to top of module
  * make it part of package env and analysis-repo env
* update library_code section in docs or move it to MOAD docs



* TODO:
  * add https://sphinx-copybutton.readthedocs.io/ to add copy button functionality to Sphinx code blocks
    * SalishSeaCmd - done 8feb26 in PR#127, improved 18feb26 in PR#131
    * NEMO-Cmd - done 24feb26 in PR#131
    * MOAD/docs - done 25feb26 in PR#65
    * moad_tools - done 28jun26 in PR#145
    * SalishSeaNowcast - done 3jul26 in PR#476
    * salishsea-site - done 18nov26 in PR#195

    * AtlantisCmd
    * ECget
    * NEMO_Nowcast
    * Reshapr
    * SalishSeaCast/docs
    * tools



* Migrate to `pixi`:
  * gha-workflows - done 17dec25 in PR#82
  * NEMO-Cmd - done 6jan26 in PR#121
  * SalishSeaCmd - done 13jan26 in PR#121
  * SalishSeaCast/docs - done 14jan26 in PR#74
  * MOAD/docs - done 22jan26 in PR#62
  * SOG-Bloomcast-Ensemble - done 12feb26 in PR#100
  * NEMO_Nowcast - done 12mar26 in PR#93
  * cookiecutter-analysis-repo - done 1apr26 in PR#49
  * AtlantisCmd - done 6apr26 in PR#108
  * PythonNotes - done 10apr26 in PR#5
  * Reshapr - done 22apr26 in PR#194
  * moad_tools - done 4jun26 in PR#135
  * SalishSeaNowcast - done 25jul26 in PR#477
  * salishsea-site - done 17nov26 in PR#192-194
  * erddap-datasets - done 27nov26 in PR#120

  * tools/SalishSeaTools
  * SOG
  * ECget
  * analysis-doug
  * SOG-Bloomcast ??


* Python 3.14:
  * NEMO-Cmd - done 18oct25 in PR#114
  * SalishSeaCmd - done 13nov25 in PR#115
  * AtlantisCmd - done 17nov25 in PR#90
  * MOAD/docs - done 19nov in commit 8b73c7d43
  * Reshapr - done 20nov25 in PR#168
  * gha-workflows - done 17dec25 in PR#82
  * SalishSeaCast/docs - done 14jan26 in PR#74
  * SOG-Bloomcast-Ensemble - done 12feb26 in PR#100
  * NEMO_Nowcast - done 12mar26 in PR#93
  * cookiecutter-analysis-repo - done 1apr26 in PR#49 (via migration to Pixi)
  * PythonNotes - done 10apr26 in PR#5 (via migration to Pixi)
  * moad_tools - done 4jun26 in PR#135 (via migration to Pixi)
  * SalishSeaNowcast - done 25jul26 in PR#477
  * salishsea-site - done 18nov26 in PR#192 (via migration to Pixi)
  * erddap-datasets - jumped to 3.15 on 27nov26 in PR#120 (via migration to Pixi)

  * workflows available for testing:
    * tools/SalishSeaTools
  * no workflows:
    * SOG
    * ECget
    * analysis-doug
    * SOG-Bloomcast ??


* Python 3.15:
  * erddap-datasets - done 27nov26 in PR#120 (via migration to Pixi)

  * workflows available for testing:
    * NEMO-Cmd
    * SalishSeaCmd
    * AtlantisCmd
    * MOAD/docs
    * Reshapr
    * gha-workflows
    * SalishSeaCast/docs
    * SOG-Bloomcast-Ensemble
    * NEMO_Nowcast
    * cookiecutter-analysis-repo
    * PythonNotes
    * moad_tools
    * SalishSeaNowcast
    * salishsea-site
    * tools/SalishSeaTools
  * no workflows:
    * SOG
    * ECget
    * analysis-doug
    * SOG-Bloomcast ??


* experiment with Python lazy imports in Python 3.15


* Susan: do we want to set up Globus on `salish` or `skookum`, or engage compstaff
  to set it up for `ocean` or wider EOAS context
  * I should get to know Stephan and discuss bigger context with him



##### ERDDAP

* update to v2.29.0
  * review v2.27.0 changes because they will be included as we jump from v2.26.0

* TODO:
  * ask Henryk about email from ERDDAP
  * clean up v1.82:
    * delete `/opt/tomcat/`
    * delete `/results/erddap-1.82`
    * remove old openjdk packages ?





##### erddap-datasets

* TODO:
  * add v21-11 info to forecast datasets `summary` attr
  * figure out why ERDDAP in unable to send emails
  * 2.11: add `emailDiagnosticsToErdData` setting
  * 2.19:
    * hyphens in datasetIDs are deprecated ???
  * 2.23: CF-1.10 vs. CF-1.6
    * `calendar: gregorian` is now deprecated in favour of `calendar: standard`
  * 2.25:
    * zarr support
    * Prometheus metrics
    * `Xinclude` in `datasets.xml`
    * `unusualActivityFailPercent` can be set to other than 25%
  * 2.26:
    * docs now on https://erddap.github.io/
    * `displayInfo` & `displayAttribute` tags that could be used for dataset citations on `data` pages



Refresh myself on Fortran in VS Code and on-the-fly compilation; prep to present to group.

* fortran.fortls.directories


* Update project name retrieval in `conf.py`:
  * branch: get-project-name
  <!-- markdownlint-disable MD031 -->
  ```python
  import tomllib
  from pathlib import Path

  ...

  with Path("../pyproject.toml").open("rb") as f:
      pkg_info = tomllib.load(f)
  project = pkg_info["project"]["name"]
  ```
  <!-- markdownlint-enable MD031 -->
  <!-- markdownlint-disable MD031 -->
  ```text
  Chg to project name retrieval from pyproject.toml

  Replaced the hardcoded project name with dynamic retrieval from
  `pyproject.toml` using `tomllib`. This ensures consistency and
  reduces manual updates for project metadata.
  ```
  <!-- markdownlint-enable MD031 -->
  * NEMO-Cmd  - done 16jan23 in d41f972e
  * SalishSeaCmd - done 16jan23 in 6780a1af
  * SOG-Bloomcast-Ensemble - done 15feb25 in PR#65
  * SalishSeaNowcast - done 16feb25 in PR#333
  * AtlantisCmd - done 17feb25 in PR#64
  * NEMO_Nowcast - done 17feb25 in PR#68
  * Reshapr - done 17feb25 in PR#151
  * salishsea-site - done 17feb25 in PR#109
  * moad_tools - done 17feb25 in PR#89

  * tools
  * ECget
  * SOG



TODO:

* modernize packaging:
  * Reshapr - done 30oct23 in PR#101
  * moad_tools - done 18dec23 in PR#48
  * salishsea-site - done 22apr24 in PR#78
  * NEMO_Nowcast - done 27nov24 in PR#61
  * AtlantisCmd - done 1dec24 in PR#49
  * Marlin - extract from tools and archive without modernization
  * SalishSeaTools - done 9jan25 in PR#122
  * SOG-Bloomcast-Ensemble - done 15feb25 in PR#65

  * SOG
  * ECget
  * cookiecutter-MOAD-pypkg
  * SOG-Bloomcast ??



TODO:

* review and clean up permissions in GitHub orgs


Here's the PyCharm commit message generation prompt that keeps getting overwritten by updates:

  Avoid overly verbose descriptions or unnecessary details.

  Start with a short sentence in imperative form, no more than 50 characters long.

  Then leave an empty line and continue with a more detailed explanation.

  Write only one sentence for the first part, and two or three sentences at most for the detailed explanation.


Because I can never remember how to get a git feature branch that I set aside back into working
state:

* ref: <https://www.atlassian.com/git/tutorials/merging-vs-rebasing>
* git switch feature
* git rebase main
* In PyCharm > Git > Log context menu "Rebase 'feature' onto 'main'"
* **BUT** if the changes in the feature branch overlap files in main, it's possible that
  a merge will be required


Repos that use readthedocs:

* active:
  * AtlantisCmd
  * ECget
  * NEMO-Cmd
  * NEMO_Nowcast
  * Reshapr
  * SalishSeaCmd
  * SalishSeaCast/docs
  * tools
  * SalishSeaNowcast
  * salishsea-site
  * MOAD/docs
  * moad_tools
* archived:
  * Make-MIDOSS-Forcing
  * midoss-docs
  * MoaceanParcels
  * MOHID-Cmd
  * rpn-to-gemlam
  * WWatch3-Cmd
