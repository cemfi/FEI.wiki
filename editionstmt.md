# editionstmt

The `editionstmt` element is the container element for version information about the film. It contains one or more `edition` elements that each provide data like release date or duration as well as the possibility to link a source file.

## Definition

```
element editionstmt {
    element edition {
        element date { text },
        element duration { timecode }?,
        element source { filepath }?,
        attribute id { "current" | text }
    }+
}
```

## Usage

```xml
<editionstmt>
    <edition id="current">
        <date>April 2001</date>
        <duration>00:09:22</duration>
        <source>Father and Daughter HD.mp4</source>
    </edition>
    <edition id="04jpth">
        <date>2004</date>
        <desc>theatrical</desc>
    </edition>
</editionstmt>
```

## MEI

[![MEI reference](../raw/master/docs/mei_reference.png)](http://music-encoding.org/guidelines/v3/elements/editionstmt.html)