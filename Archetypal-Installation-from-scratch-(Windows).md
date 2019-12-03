Download MiniConda (or the full Anaconda) found at the following URL: [https://docs.conda.io/en/latest/miniconda.html](https://docs.conda.io/en/latest/miniconda.html)

Launch the executable and select the following settings:
* InstallationType=JustMe
* AddToPath=Yes
* RegisterPython=Yes
* Installation path=%UserProfile%\Miniconda3

Verify if the installation is ok by running `conda list` in the command line (make sure to open a new command line window just in case). You should see something like this:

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

