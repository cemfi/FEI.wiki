The `motion` element describes motion in any given frame. It contains a `from` and a `to` element that each contain a location in the frame. The `motion` element typically resides inside a [quantitative item](quantstmt).

## Definition

```
element motion {
    element from { text },
    element to { text }
}
```

## Usage

```xml
<quantstmt>
    <quantitem type="motion">
        <motion>
            <from>r</from>
            <to>l</to>
        </motion>
    </quantitem>
</quantstmt>
```

