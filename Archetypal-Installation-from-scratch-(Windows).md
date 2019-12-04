## Make sure you have the right python environment

This first step should be helpful for users that are not familiar with python environments. If you already have python installed and think that you can manage the installation a new package using `pip`, then you can skip to the next section.

### Download MiniConda (or the full Anaconda) 
found at the following URL: [https://docs.conda.io/en/latest/miniconda.html](https://docs.conda.io/en/latest/miniconda.html)

### Launch the executable and select the following settings:
* InstallationType=JustMe
* AddToPath=Yes
* RegisterPython=Yes
* Installation path=%UserProfile%\Miniconda3

### Verify the installation
Check if everything is ok by running `conda list` in the command line (make sure to open a new command line window just in case). You should see something like this:

```
C:\Users\archetypal>conda list
# packages in environment at C:\ProgramData\Miniconda3:
#
# Name                    Version                   Build  Channel
asn1crypto                1.2.0                    py37_0
ca-certificates           2019.10.16                    0
certifi                   2019.9.11                py37_0
...
win_inet_pton             1.1.0                    py37_0
wincertstore              0.2                      py37_0
yaml                      0.1.7                hc54c509_2

```

## Install EnergyPlus
EnergyPlus is a prerequisite of archetypal. It must be installed beforehand. Moreover, archetypal contains routines that may download IDF components that are coded in earlier versions of EnergyPlus (e.g., 7.1). For this reason, users should also download the [supplementary conversion programs](http://energyplus.helpserve.com/Knowledgebase/List/Index/46/converting-older-version-files).

This installation procedure can be automated with the following [script](https://gist.github.com/samuelduchesne/aef233396167e0f961df3d62a193573e) which will download and install EnergyPlus as well as the supplementary conversion programs.

To use the script, follow the next steps. Theses commands will change the current directory to the user's Downloads folder. Then the script will be downloaded using the `git clone` command. Finally the script will be executed. Copy the whole code block below in the command line and Hit `&Enter: ⏎`.

```
cd %USERPROFILE%\Downloads
git clone https://gist.github.com/aef233396167e0f961df3d62a193573e.git
cd aef233396167e0f961df3d62a193573e
install_eplus_script.cmd
```