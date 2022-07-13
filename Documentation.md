## FRED Python API
This documentation will guide you through using the `fred-py-api` python package, from installation to fetching datasets & more in notime!

### Installation
 1. Create a new python virtual environment:
    ```
    $ python3 -m venv env
    $ source env/bin/activate
    $ pip install -U pip
    ```
 2. Install FRED Python API:
    ```
    $ pip install fred-py-api
    ```
 3. Basic usage using environment variables:
    ```
    $ export FRED_API_KEY="<your API key>"
    $ python3
    $ >>> from fredapi import FredAPI
    $ >>> client = FredAPI()
    $ >>> client.get_series_observations("dff", observation_start="2022-06-01")
    ```
### Usage
Make sure you have a [FRED](https://fred.stlouisfed.org/docs/api/fred/) API key. If you need to obtain one, please follow the instructions [HERE](https://fred.stlouisfed.org/docs/api/api_key.html).

 1. 
    