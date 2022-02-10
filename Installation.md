Yasb is written using [Python 3.9.0](https://www.python.org/downloads/release/python-390/) and makes use of several features which are not available in earlier versions of Python 3.

[Install Python 3.9](https://www.python.org/downloads/)

**NOTE**: Some modules, such as [winrt](https://pypi.org/project/winrt/), **do not yet support Python 3.10**.

## How are you installing yasb?
- ~~release - TODO~~
- ~~scoop - TODO~~
- [from source](#installing-from-source)

***

### Installing from source
#### Pulling the repository
In order to run Yasb locally, clone the source code repository:

```bash
git clone https://github.com/denBot/yasb.git
````

#### Python Requirements
Yasb makes use of several python packages, including PyQt6, pytz, cerberus and watchdog. These packages are **required to run Yasb**. 

To install the python requirements, enter the repository directory in your terminal of choice and run:

```bash
pip install -r requirements.txt
```

#### Running the application

```bash
python src/main.py
```

or run using pythonw

```bash
pythonw src/main.py
```

***

To find out how to configure Yasb, please refer to [Configuration](https://github.com/denBot/yasb/wiki/Configuration).

If the application fails to start or crashes at any point, please have a look at the log file `yasb.log` which will be created within your configuration directory.