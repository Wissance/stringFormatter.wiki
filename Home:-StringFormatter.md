### 1. Description

`StringFormatter` is a **FAST** Golang library (module) that helps to build text from templates.

There are following features:

1. Any custom text formatting, as a result we getting _**text**_

* `stringFormatter.Format(pattern, ...)` <- for making text with variant number of arguments
* `stringFormatter.FormatComplex(pattern, dict)` <- for making text using `map[string]interface{}` where key is using for replace {key} in pattern

2. Convert map to string, as a result we getting _**multilined text**_

* `stringFormatter.MapToString(dictionary, keyValueSeparator, lineSeparator)`