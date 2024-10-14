## Interceptors Documentation
The requestInterceptor and responseInterceptor functions are designed to modify outgoing HTTP requests and incoming responses within an API client. They leverage the lodash library for object manipulation and custom utility functions for URL mapping and quarantine segment addition.

**Exports**

requestInterceptor: Function to modify outgoing HTTP requests.

responseInterceptor: Function to modify incoming HTTP responses.

# requestInterceptor
The requestInterceptor function modifies the request object before it is sent to the server. It allows for URL mapping and prefix merging based on the application's model.

**Parameters**
* getModel: Function
A function that retrieves the current model data, including API configuration and request settings.

* request: Object
The request object that contains configuration details such as the URL, headers, and other request-specific options.

* debug: Boolean (default: false)
A flag that, when set to true, enables additional console logging for debugging purposes.

# Internal Logic
**Dictionary Retrieval:**

Retrieves the API configuration dictionary from the model.

**URL Mapping:**

Maps the request URL using the mapUrls function, replacing it with an alternative URL based on the retrieved dictionary.

**Request Settings:**

Retrieves request settings, including whether to merge headers and any prefix to be added to the endpoint path.

If enabled, the prefix is merged with the URL using the addQuarantineSegmentToUrl function.

**Debug Logging:**

Logs details about the request configuration to the console if debugging is enabled.

**Return Value**

Returns the modified request object.

# Example Usage
```code
import axios from 'axios';
import { requestInterceptor } from './path/to/interceptors';

const axiosInstance = axios.create();

axiosInstance.interceptors.request.use((request) => {
  return requestInterceptor({
    getModel: modelGetterFunction,
    request,
    debug: true,
  });
});
````

## Summary

The requestInterceptor and responseInterceptor functions enhance an API client's ability to manage requests and responses dynamically. By integrating model data and providing customizable URL mappings, they ensure that the application can adapt to different API configurations and environments seamlessly.