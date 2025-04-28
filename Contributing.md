This repository contains the core codebase for sites such as [Genomes on a Tree (GoaT)](https://goat.genomehubs.org), [BoaT](https://boat.genomehubs.org), and [MolluscDB](molluscdb.genomehubs.org). We welcome contributions in the form of bug reports, feature requests, documentation or code and this pages sets out some guidelines to help you get started.

# Creating issues

## Report a bug

If something is not working as you would expect, please check the [issues](https://github.com/genomehubs/genomehubs/issues) page to see if it has already been reported. If you think the data in one of the GenomeHubs sites are wrong, please check the issues in the corresponding data repository (e.g. [genomehubs/goat-data](https://github.com/genomehubs/goat-data/issues)).

If you can't find an existing issue, feel free to create a [new issue](https://github.com/genomehubs/genomehubs/issues/new) with a clear description of how to replicate the issue including the corresponding URL if relevant and any error messages in full. If there was an error retrieving data from the API, please let us know what time the error occurred so we can check the logs for any further information.

## Suggest a feature

If you have an idea for a new feature or want to suggest improvements to an existing feature, again please check the [issues](https://github.com/genomehubs/genomehubs/issues) page to see if anything similar is planned or has already been suggested. Suggestions for site-specific content that would make use of existing functionality, e.g. adding a specific search template to GoaT or adding a new linkout from BoaT record pages are best directed to the issues pages of the relevant UI repository, (e.g. [genomehubs/goat-ui](https://github.com/genomehubs/goat-ui/issues), [genomehubs/boat-ui](https://github.com/genomehubs/boat-ui/issues), etc.).

If you can't find an existing feature suggestion, please create a [new issue](https://github.com/genomehubs/genomehubs/issues/new) describing your feature.

## Ask a question

The GenomeHubs codebase supports a number of sites so the best place to find the answers to questions may not always be obvious. If you have a question about a specific site, the best place to start is often on the Help pages of the relevant UI, e.g at [goat.genomehubs.org/help](https://goat.genomehubs.org/help) or searching the issues pages. If your question is not answered elsewhere, please feel free to make a [new issue](https://github.com/genomehubs/genomehubs/issues/new) to ask you question or suggest an improvement to the existing documentation.

# Work on an issue

If you would like to contribute code or documentation, please get in touch by commenting on an existing issue or creating a new one as described above and ask for it to be assigned to you. Some issues are more suitable for first time contributors than others and some may have dependencies on other open issues so please check before you start writing code to make sure you are working on something that we will be able to merge.

The [genomehubs/genomehubs](https://github.com/genomehubs/genomehubs) repository includes command line, API and UI oriented code in separate subdirectories. Bug fixes and new features may require changes in just one of these subdirectories or across two or three. Guidance for working on each aspect of the codebase is provided below.

## Develop branch

Active development takes place on the develop branch so before you start writing code, make sure you are working on a local fork of the develop branch, or a feature branch based off develop. When you are ready to make a pull request, please make the PR against the public develop branch.

## Development environment

The genomehubs codebase has a few conventions that we like to follow. The repository includes a `.vscode/settings.json` to help apply these settings in vscode and configuration files for flake8, black, isort, eslint and prettier extensions. We also follow code style recommendations from the Sourcery plugin. As part of a move to adopt these standards throughout the codebase, code style actions have been set to run on incoming Pull Requests, these actions will likely fail due to legacy code, but can be used to check that modified files comply with the project conventions.

Instructions below are intended as a starting point. If you encounter missing development dependencies not mentioned here, please open a new issue/submit a PR to include the missing information.

### Command line

The `src/genomehubs` subdirectory contains python code for a command line inteface used to process and load data files into the elasticsearch index. Some of these steps are in the process of being rewritten as part of the rust-based [`blobtk`](https://github.com/genomehubs/blobtk) project. The command line code is distributed as a pip package and is intended to be packaged in order to be run. While developing the code, it can be packaged locally by running the `pip_install_latest.sh` script in the root directory to package and install into the local environment.

### API

Code for the GenomeHubs API is written in javascript using OpenAPI/Express frameworks and is found in the `src/genomehubs-api` subdirectory. Developing the API requires a running elasticsearch instance with test data loaded into genomehubs indices. Using Docker, this can be configured as

```
# Start ElasticSearch
DOCKERNAME=gh-dev
ES_DATA_DIR=$HOME/projects/genomehubs/data/$DOCKERNAME
ES_PORT=9200
mkdir -p $DATA_DIR
docker run -d --name $DOCKERNAME \
    -v $ES_DATA_DIR:/usr/share/elasticsearch/data \
    -p $ES_PORT:9200 \
    -e "xpack.security.enabled=false" \
    -e "discovery.type=single-node" \
    -e "action.destructive_requires_name=false" \
    -e "search.max_buckets=16384" \
    elasticsearch:8.17.2
```

Sample data may be loaded with the `load_goat_test_data.sh` script:

```
./tests/integration_tests/scripts/load_goat_test_data.sh
```

To run a development server you will need node >= 18 installed locally, then the local API code can be started by running

```
ES_PORT=9200
export GH_API_PORT=3000
export GH_HUBNAME=goat
export GH_NODE=http://localhost:$ES_PORT
export GH_HUBPATH=$HOME/projects/genomehubs/${GH_HUBNAME}-resources
mkdir -p $GH_HUBPATH
export GH_RELEASE=2021.10.15
cd src/genomehubs-api
npm install
npm start
```

### UI

The GenomeHubs UI is a javascript / React frontend with code in `src/genomehubs-ui`. The UI code requires an API instance to connect to, which may be a public API, e.g. https://goat.genomehubs.org/api/v2 or a local API set up following the steps above. Running the UI locally requires node >= 18 and can be started with:

```
GH_API_PORT=3000
export GH_CLIENT_PORT=8880
export GH_SITENAME=GoaT
export GH_API_URL=http://localhost:$GH_API_PORT/api/v2
export GH_BASENAME=
export GH_PAGES_PATH=
# or
# export GH_API_URL=https://goat.genomehubs.org/api/v2
cd src/genomehubs-ui
npm install
npm run client
```

#### Storybook

We have begun isolating component development with [storybook](https://storybook.js.org). To open the storybook UI, use the `npm run storybook` command from within the `src/genomehubs-ui` directory.

To add a new story to a component, create a file with the same prefix and use the `.stories.jsx` extension. 

Components that usually access variables from the redux store will need to use mocked versions of any higher-order components (hocs), e.g. using `import withColors from "#hocs/withColors";` in place of `import withColors from "../hocs/withColors";` to allow it to use `withcolors.jsx` or `withColors.mock.jsx`, depending on the context.

For a hoc to be importable in this way, it needs to have a corresponding entry in `package.json`, e.g.
```
  "imports": {
    "#hocs/withColors": {
      "storybook": "./src/client/views/hocs/withColors.mock.jsx",
      "default": "./src/client/views/hocs/withColors.jsx"
    },
    ...
```