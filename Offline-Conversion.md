#

```mermaid
graph TD;
    fonts/apache/*/METADATA.pb-->fontmeta.json;
    fonts/ofl/*/METADATA.pb-->fontmeta.json;
    fonts/ufl/*/METADATA.pb-->fontmeta.json
    fonts/axisregistry/Lib/axisregistry/axes.proto --> axes.json;
    fontmeta.json  --> browse
    axes.json --> browse
    classification.json --> browse
    

```

