The `genrestmt` (Genre statement) is the container for one or more `genreitem` elements that each provide a genre from the [list of available genres](List-of-available-genres).

## Definition

```
element genrestmt {
    element genreitem { genreitem }+
}
```

## Usage

```xml
<genrestmt>
    <genreitem>Animation</genreitem>
    <genreitem>Short</genreitem>
    <genreitem>Drama</genreitem>
</genrestmt>
```

