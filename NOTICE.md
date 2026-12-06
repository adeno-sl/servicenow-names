# Notices

The files of this repository are generated from three sources. Two come with a licence; their notices follow, with what
was taken from the source.

- **A ServiceNow test instance**: names, labels and settings read from it (names.tsv.gz, names-local.tsv.gz,
  fields.tsv.gz, menus.tsv.gz and facts/). Instance metadata; no licence text comes with it.
- **ServiceNow's documentation** (github.com/ServiceNow/ServiceNowDocs, the release families in SNAPSHOT), Apache
  License 2.0 (full text in LICENSE-Apache-2.0.txt). Changed: names, the paths of the pages that state them and a
  short excerpt of the sentence that states a name were extracted from the pages, into names.tsv.gz (the docs,
  description and doc_paths columns), names-local.tsv.gz (some descriptions), facts/ (the context of the differs rows)
  and apis.tsv.gz (the documented rows: class and method names with their page). No page is copied whole.
- **@servicenow/glide 27.0.5** (npm), MIT License. Changed: class and method names were extracted from its
  type declarations into apis.tsv.gz (the declared rows). The declaration files are not copied.

## ServiceNow documentation: Apache License 2.0

The notice from ServiceNowDocs' LICENSE; the full text of the License is in LICENSE-Apache-2.0.txt.

```
              Copyright 2026 ServiceNow

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

## @servicenow/glide: MIT License

```
MIT License

Copyright (c) 2024 ServiceNow Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
