The `webtools` module is geared towards providing utilities for web-related operations such as searching, checking URLs, and getting user-agent strings among others. The module leverages various libraries including `requests`, `beautifulsoup4`, and `duckduckgo_search` to deliver these functionalities.

## Classes and Functions

### `NonIterable` Class
This generic class is designed to ensure that a given value is not iterable.

```python
class NonIterable(Generic[T]):
    def __init__(self, value: T) -> None:
        ...
```

### `get_useragent` Function
Returns a randomly selected user-agent string from a predefined list of user-agents.

```python
def get_useragent() -> str:
    ...
```

### `check_url` Function
Checks the accessibility of a given URL and whether it's crawlable, based on the title and other optional parameters.

```python
def check_url(url: str, urlTitle: str, inTitle: Optional[Union[str, List[str]]]=None, blacklisted_websites: Optional[list]=None) -> Optional[str]:
    ...
```

### `is_crawlable` Function
Determines if a given URL can be crawled by checking the `robots.txt` file of the website.

```python
def is_crawlable(url: str) -> bool:
    ...
```

### `Search` Class
A class providing search functionalities through various providers like Google, DuckDuckGo, and Bing.

#### `google_provider` Method
Executes a search on Google and returns the first crawlable URL found for the given queries.

```python
def google_provider(self, queries: Union[str, List[str]], blacklisted_websites: Optional[list]=None) -> Optional[str]:
    ...
```

#### `duckduckgo_provider` Method
Utilizes the DuckDuckGo Instant Answer API to execute a search and return results.

```python
def duckduckgo_provider(self, queries: Union[str, List[str]], blacklisted_websites: Optional[list]=None) -> Optional[Union[bool, str]]:
    ...
```

#### `duckduckgo_search_provider` Method
Executes a search on DuckDuckGo using the `duckduckgo_search` library and returns the first crawlable URL found for the given queries.

```python
def duckduckgo_search_provider(self, queries: Union[str, List[str]], blacklisted_websites: Optional[list]=None) -> Optional[str]:
    ...
```

#### `bing_provider` Method
Executes a search on Bing and returns the first crawlable URL found for the given queries.

```python
def bing_provider(self, queries: Union[str, List[str]], blacklisted_websites: Optional[list]=None) -> Optional[str]:
    ...
```

### All the above providers have the same 3 functions to use, with a slight difference:
- `..._search`: The basic search function usually has this syntax
-> ```python
        def ..._search(
                query: str, 
                user_agent: str, 
                num_results: Optional[int]=10
        ) -> Generator[Dict[str, str], None, None]:
```
- `perform_search`: A fleshed out function, that can be used without much code. It usually has this syntax
-> ```python
        def perform_search(
                query: str, 
                num_results: Optional[Union[int, None]]=10, 
                batch_size: Optional[int]=10, 
                check: Optional[bool]=True, 
                blacklisted_websites: Optional[list]=None
        ) -> List[str]:
```
- `search_queries`: A more complex version of the perform_search function. It can do everything it can and more at the cost of more code. The syntax is mostly
-> ```python
        def search_queries(
                queries: Union[str, List[str]], 
                num_results: int, 
                batch_size: Optional[int]=10, 
                blacklisted_websites: Optional[list]=None, 
                per_query: Optional[bool]=True, 
                sort_per_query: Optional[bool]=False, 
                check: Optional[bool]=True
        ) -> Union[List[str], List[List[str]]]:
```

## Usage Examples

### Checking URL Accessibility and Crawlability
You can use the `check_url` function to check the accessibility and crawlability of a URL.

```python
from aplustools.webtools import check_url

url_check = check_url(url="https://example.com", urlTitle="Example Domain")
print(url_check)  # Returns the URL if it's accessible and crawlable, otherwise None
```

### Determining if a URL is Crawlable
To check if a particular URL is crawlable based on its `robots.txt` file, you can use the `is_crawlable` function.

```python
from aplustools.webtools import is_crawlable

crawl_check = is_crawlable(url="https://example.com")
print(crawl_check)  # Returns True if crawlable, otherwise False
```

### Performing a Search Using Google
The `Search` class provides the `google_provider` method to perform a search using Google.

```python
from aplustools.webtools import Search

search_instance = Search()
google_search_result = search_instance.google_provider(queries="Python programming")
print(google_search_result)  # Returns the first crawlable URL found for the query
```

### Performing a Search Using DuckDuckGo
Similarly, you can use the `duckduckgo_provider` method to perform a search using DuckDuckGo.

```python
duckduckgo_search_result = search_instance.duckduckgo_provider(queries="Python programming")
print(duckduckgo_search_result)  # Returns the first crawlable URL found for the query
```

### Performing a Search Using Bing
And the `bing_provider` method to perform a search using Bing.

```python
bing_search_result = search_instance.bing_provider(queries="Python programming")
print(bing_search_result)  # Returns the first crawlable URL found for the query
``` 