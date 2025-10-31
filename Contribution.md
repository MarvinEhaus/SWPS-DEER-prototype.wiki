
To contribute to the wallet, make sure you meet the prerequisites in [Getting Started](Home).

The basic usage of the wallet is also described in [Getting Started](Home) as well as adding new 
credentials, presentations and circuits.

## Build & Verify

After cloning the repository, run the following command in the project root directory to initialize the circomlib 
submodule, required to compile the circom-files:

```bash
git submodule update --init --recursive --remote
```

When run the following in the project root directory to verify everything is working:

```bash
./gradlew check
```

## Clone this Wiki

To edit this wiki locally in your own IDE, you have to clone it as another git repository.
For this use the button in the right top corner and follow the instructions in the GitLab Wiki, or just run one of the
two bash commands below.

```bash
$ git clone git@gitlab.cc-asp.fraunhofer.de:deer/deer-prototype.wiki.git
```

```bash
$ git clone https://gitlab.cc-asp.fraunhofer.de/deer/deer-prototype.wiki.git
```
