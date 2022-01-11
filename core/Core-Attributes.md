Model attributes.

| Name | Usage | Namespace
| -- | -- | --
| Subject | Document subject | BizDoc.ComponentModel.Annotations
| Summary | Extended document details | BizDoc.ComponentModel.Annotations
| Value | Document value | BizDoc.ComponentModel.Annotations
| Currency | Document value currency, cube mapping actual currency | BizDoc.ComponentModel.Annotations
| Percentage | Cube mapping value spreading | BizDoc.ComponentModel.Annotations
| ExchangeRate | Currency exchange rate from ExchangeRates table
| Key | | System.ComponentModel.DataAnnotations
| Required | | System.ComponentModel.DataAnnotations
| Display | | System.ComponentModel.DataAnnotations
| DataType | | System.ComponentModel.DataAnnotations
| RegularExpression | | System.ComponentModel.DataAnnotations
| StringLength | Text length range | System.ComponentModel.DataAnnotations
| Range | Numeric value | System.ComponentModel.DataAnnotations
| MinLength | Text length | System.ComponentModel.DataAnnotations
| MaxLength | Text length | System.ComponentModel.DataAnnotations
| Hint | Angular FormField | BizDoc.ComponentModel.Annotations
| Column | Sql type | System.ComponentModel.DataAnnotations.Schema
| VersionIgnore | | BizDoc.ComponentModel.Annotations
| Switch | Use slide toggle on boolean | BizDoc.ComponentModel.Annotations
| Address | Populate addresses from Google maps. Set googleMaps on BizDocModule.forRoot() | BizDoc.ComponentModel.Annotations
| DocumentId | Set document Id as database table key | BizDoc.ComponentModel.Annotations
| Line | Collection numerator for database | BizDoc.ComponentModel.Annotations
| JsonIgnore | | System.Text.Json.Serialization
| JsonPropertyName | | System.Text.Json.Serialization
| JsonConverter | | System.Text.Json.Serialization
| XmlIgnore | | System.Xml.Serialization
| XmlAttribute | | System.Xml.Serialization
| XmlArray | | System.Xml.Serialization
| XmlArrayItem | | System.Xml.Serialization
| ListType | Map property to _type_, bind to _positions_ | BizDoc.ComponentModel.Annotations
| ValueResolver | Resolve value from code | BizDoc.ComponentModel.Annotations
| Template | Match Angular @BizDoc selector | BizDoc.ComponentModel.Annotations
| CubeMapping | Map _cube axes_ | BizDoc.ComponentModel.Annotations
| ScheduleMapping | Map a date to schedule | BizDoc.ComponentModel.Annotations
| LocationMapping | * Experimental, Geo location | BizDoc.ComponentModel.Annotations

```c#
public class MyModel {
  [Summary]
  public string Purpose { get; set; }
  ...
}
```
