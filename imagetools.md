This module provides a set of classes and methods to manage images both locally and remotely. It offers functionalities like adding, removing, executing functions on images, as well as handling offline and online images.

## Classes

### ImageManager

`ImageManager` serves as a container for managing `OfflineImage` and `OnlineImage` instances.

#### Methods

- `__init__(self, base_location: str)`: Initializes an `ImageManager` instance with a base location for storing images.
- `add(self, ImageClass: Type[Union['OfflineImage', 'OnlineImage']], *args, **kwargs) -> int`: Adds an image to the manager and returns its index.
- `remove(self, index: int)`: Removes an image from the manager by index.
- `execute(self, index: int, function, *args, **kwargs)`: Executes a function on an image by index.

### OfflineImage

`OfflineImage` represents an image stored locally.

#### Methods

- Various methods for loading image data, saving images, converting image formats, and encoding/decoding images to/from base64.

### OnlineImage

`OnlineImage` extends `OfflineImage` to represent an image accessible via a URL. In the future this will accept and use requests.session for better connection pooling.

#### Methods

- Methods for downloading images or logos from URLs, with error handling for various HTTP and URL issues.

## Usage

```python
from ImageManager import ImageManager, OfflineImage, OnlineImage

# Create an ImageManager instance
img_manager = ImageManager(base_location='./images') # Passing of base path optional for now

# Add an offline image
offline_img_index = img_manager.add(OfflineImage, path='./path/to/image.jpg')

# Add an online image
online_img_index = img_manager.add(OnlineImage, current_url='http://example.com/image.jpg')

# Execute a method on an image
img_manager.execute(offline_img_index, 'save_image', base_location='./images', img_data=b'...', original_name='new_image')

# Remove an image
img_manager.remove(offline_img_index)
```