To get this project up and running, just follow these simple steps.

### Prerequisites

In order to get FlatlandASP up and running the only prerequisite is [Python](https://www.python.org/). To avoid conflicts with Flatland it is currently recommended to use **Python 3.10**.

### Installation

1. Clone this repository

```sh
git clone https://github.com/VictosVertex/flatland-asp.git
```

2. Create a new python virtual environment (or use an existing one)

```sh
py -m venv my_new_python_environment
```

3. Activate the virtual environment
   <details>
   <summary>Windows</summary>

   cmd.exe

   ```sh
   source my_new_python_environment/Scripts/activate.bat
   ```

   PowerShell

   ```sh
   source my_new_python_environment/Scripts/activate.ps1
   ```

   </details>
   <details>
   <summary>Linux</summary>

   (depending on distribution):

   bash

   ```sh
   source my_new_python_environment/bin/activate
   ```

4. Go into cloned repository directory
5. Install the project as an editable package

```sh
pip install -e .
```

The project is now ready to be used in any project using the python virtual environment.
