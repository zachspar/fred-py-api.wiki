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
    $ >>> from fred import FredAPI
    $ >>> client = FredAPI()
    $ >>> client.get_series_observations("dff", observation_start="2022-06-01")
    ```
### Usage
Make sure you have a [FRED](https://fred.stlouisfed.org/docs/api/fred/) API key. If you need to obtain one, please follow the instructions [HERE](https://fred.stlouisfed.org/docs/api/api_key.html).

 1. Initialize client using environment variables:
    ```
    $ export FRED_API_KEY="<your API key>"
    $ python3
    $ >>> from fred import FredAPI
    $ >>> client = FredAPI()
    $ >>> client.get_category()
    ```
 2. Initialize client using an explicit API key:
    ```
    $ >>> from fred import FredAPI
    $ >>> client = FredAPI(api_key="<your API key>")
    $ >>> client.get_category_tags(15)
    ```
 3. Initialize client using another client object:
    ```
    $ >>> from fred import FredAPI
    $ >>> client = FredAPI(api_key="<your API key>")
    $ >>> another_client = FredAPI(base_client=client)
    $ >>> client.get_category_children(15)
    $ >>> another_client.get_series_observations("GNPCA")
    ```

### Modular API
This library was designed to be modular, and attempts to follow "[The Zen of Python](https://peps.python.org/pep-0020/)" as closely as possible. Each endpoint namespace that exists in FRED also exists in this library, and can be used separately as its own client.

* Categories Client
   ```
      $ export FRED_API_KEY="<your API key>"
      $ python3
      >>> from fred import FredAPICategories
      >>> categories_client = FredAPICategories()  # only Categories endpoints
   ```
* Releases Client
   ```
      $ export FRED_API_KEY="<your API key>"
      $ python3
      >>> from fred import FredAPIReleases
      >>> releases_client = FredAPIReleases()  # only Releases endpoints
   ```
* Series Client
   ```
      $ export FRED_API_KEY="<your API key>"
      $ python3
      >>> from fred import FredAPISeries
      >>> series_client = FredAPISeries()  # only Series endpoints
   ```
* Sources Client
   ```
      $ export FRED_API_KEY="<your API key>"
      $ python3
      >>> from fred import FredAPISources
      >>> sources_client = FredAPISources()  # only Sources endpoints
   ```
* Tags Client
   ```
      $ export FRED_API_KEY="<your API key>"
      $ python3
      >>> from fred import FredAPITags
      >>> tags_client = FredAPITags()  # only Tags endpoints
   ```
* General Client
   ```
      $ export FRED_API_KEY="<your API key>"
      $ python3
      >>> from fred import FredAPI
      >>> client = FredAPI()  # contains all endpoints
   ```

### Categories Namespace
  ```
  $ python3
  >>> from fred import FredAPICategories
  >>> client = FredAPICategories()
  ```
 - [fred/category](https://fred.stlouisfed.org/docs/api/fred/category.html) -> Get a category.
    ```
    >>> client.get_category(125)  # JSON
    {'categories': [{'id': 125, 'name': 'Trade Balance', 'parent_id': 13}]}
    >>>
    >>> xml_data = client.get_category(125, file_type="xml")  # XML
    >>> xml_data
    <Element 'categories' at 0x103231a90>
    >>> for category in list(xml_data):
    ...     print(category.attrib)
    ... 
    {'id': '125', 'name': 'Trade Balance', 'parent_id': '13'}
    >>> 
    ```

### Releases Namespace
TODO FIXME

### Series Namespace
TODO FIXME

### Sources Namespace
TODO FIXME

### Tags Namespace
TODO FIXME