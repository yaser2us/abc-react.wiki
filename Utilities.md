Here’s a documentation draft for each of the utility functions provided. This documentation explains their purpose, parameters, and behavior.

---

# Utility Functions

These utility functions provide enhanced URL handling, header merging, and data grouping by prefixes and structures. They are designed to be used in HTTP interceptors and other parts of an application where URL transformations, header merging, or data organization are needed.

## Exports

- **mapUrls**: Maps URLs based on a dictionary of mappings.
- **addQuarantineSegmentToUrl**: Adds a quarantine segment to a URL.
- **mergeHeaders**: Merges two sets of headers.
- **groupByPrefixAndStructure**: Groups data by prefix and structure for easier processing.

---

## mapUrls

The `mapUrls` function maps an input URL to an alternative URL based on a dictionary of URL mappings.

### Parameters

- **url**: String  
  The original URL to be mapped.
  
- **urlMappings**: Object  
  A dictionary object where keys are original URLs and values are their mapped alternatives.

### Returns

- The mapped URL if a mapping exists; otherwise, returns the original URL.

### Example Usage

```javascript
const originalUrl = "https://example.com/api";
const mappings = { "https://example.com/api": "https://example-alt.com/api" };
const mappedUrl = mapUrls(originalUrl, mappings);
// mappedUrl: "https://example-alt.com/api"
```

---

## addQuarantineSegmentToUrl

The `addQuarantineSegmentToUrl` function inserts a quarantine segment into a URL's path after the domain. This is useful for adding path segments dynamically based on certain conditions.

### Parameters

- **originalUrl**: String  
  The URL to be modified.
  
- **quarantineSegment**: String (default: `""`)  
  The segment to insert into the URL’s path. If empty, the URL remains unchanged.

### Returns

- The modified URL with the quarantine segment added, if provided.

### Example Usage

```javascript
const url = "https://example.com/api";
const modifiedUrl = addQuarantineSegmentToUrl(url, "quarantine");
// modifiedUrl: "https://example.com/quarantine/api"
```

---

## mergeHeaders

The `mergeHeaders` function merges two sets of headers, giving precedence to the second set in case of conflicts.

### Parameters

- **originalHeaders**: Object (default: `{}`)  
  The initial set of headers.

- **newHeaders**: Object (default: `{}`)  
  The new headers to merge with the original headers.

### Returns

- An object containing the merged headers.

### Example Usage

```javascript
const originalHeaders = { "Content-Type": "application/json" };
const newHeaders = { Authorization: "Bearer token" };
const mergedHeaders = mergeHeaders(originalHeaders, newHeaders);
// mergedHeaders: { "Content-Type": "application/json", Authorization: "Bearer token" }
```

---

## groupByPrefixAndStructure

The `groupByPrefixAndStructure` function organizes data by splitting keys on hyphens (`-`) and grouping by the prefix (the first part of each key). This can be used to structure data based on specific prefixes like `"api"`, `"response"`, `"navigation"`, and `"context"`.

### Parameters

- **data**: Object  
  The data object to be grouped, where each key is a string with a prefix (e.g., `"api"`, `"response"`, etc.).

### Returns

- A new object with data grouped by the prefix.

### Example Usage

```javascript
const data = {
  "api-getUser": { defaultValue: "defaultUser", result: "user1" },
  "response-userData": { result: { id: 1, name: "John" } },
};
const groupedData = groupByPrefixAndStructure(data);
/* groupedData:
{
  api: { defaultUser: "user1" },
  response: { id: 1, name: "John" }
}
*/
```

---

## Summary

These utility functions provide a range of features to facilitate URL handling, header management, and data organization within applications. They are ideal for use cases such as HTTP request/response processing, dynamic URL transformation, and structured data handling.