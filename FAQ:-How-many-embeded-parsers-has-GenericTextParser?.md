The current version of _org.bytemechanics.commons.string.GenericTextParser_ brings the following embedded parsers:
* _java.lang.Boolean_
* _java.lang.Character_
* _java.lang.Short_
* _java.lang.Integer_
* _java.lang.Long_
* _java.lang.Float_
* _java.lang.Double_
* _java.math.BigDecimal(with format "#,##0.0#")_
* _java.lang.String_
* _java.time.LocalTime_ (with _java.time.DateTimeFormatter.ISO_TIME_ format)
* _java.time.LocalDate_ (with _java.time.DateTimeFormatter.ISO_DATE_ format)
* _java.time.LocalDateTime_ (with _java.time.DateTimeFormatter.ISO_DATE_TIME_ format)
* _java.lang.Enum_
* _java.nio.file.Path_

But feel free to create an issue to request new Java embedded parsers.