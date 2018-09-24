The `notesstmt` (Notes statement) element is the container for annotations. The `annot` (annotation) element may contain frame references as well as captions or general descriptions.

## Definition

```
element notesstmt {
    element annot {
    	attribute type { text }?,
    	attribute target { timecode }?,
    	text | (
    		element frame {
                attribute target { timecode },
                text | (
                	element caption { text }?,
                	element framedesc { text }?
                )
    		}
    	)
    }+
}
```

## Usage

```xml
<notesStmt>
    <annot type="sceneSummary">
        <frame target="00:00:24:22">
            <caption>Vorspann</caption>
            <frameDesc>Weißer Text auf schwarzem Grund</frameDesc>
        </frame>
    </annot>
</notesStmt>
```

