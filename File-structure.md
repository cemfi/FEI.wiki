The basic structure of an FEI document contains the `fei`-tag as well as its two children `fhead` and `fbody`.

### `fhead` - Metadata

The `fhead` element contains all metadata for the film such as the used version, production info and a crew list.

An FEI document that represents typical fhead usage is [available in the sample section](../blob/master/examples/fhead-sample/fhead-sample.fei)

```xml
<fhead>
    <titlestmt>...</titlestmt>
    <editionstmt>...</editionstmt>
    <prodstmt>...</prodstmt>
    <genrestmt>...</genrestmt>
    <crewlist>...</crewlist>
</fhead>
```

### `fbody` - The data

The data of an FEI-file is stored in the document body, the `fbody` element. There are several ways data can be stored. At the moment, the `fbody` covers quantitative data and film protocols with the division in sequence, scene and shot.

For the `fbody` element, a [sample encoding is available in the repository](..//blob/master/examples/fbody-sample/fbody-sample.fei)

```xml
<fbody>
	<quantstmt type="measure" id="measure_up">...</quantstmt>
    <quantstmt type="measure" id="measure_down">...</quantstmt>
    <shotstmt>...</shotstmt>
</fbody>
```