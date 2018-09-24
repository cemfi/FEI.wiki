A `sequencestmt` (Sequence statement) may contain one or more `sequence` elements.

## Definition

```
element sequencestmt {
    element sequence { sequence }+
}
```

## Usage

```xml
<sequenceStmt>
    <sequence id="1">
        <summary>Vorspann</summary>
        <timecodeStart>00:00:00</timecodeStart>
        <timecodeEnd>00:01:36</timecodeEnd>
        <duration>00:01:36</duration>
    </sequence>
    <sequence id="2">
        <summary>Vorspann</summary>
        <timecodeStart>00:00:00</timecodeStart>
        <timecodeEnd>00:01:36</timecodeEnd>
        <duration>00:01:36</duration>
    </sequence>
</sequenceStmt>
```

