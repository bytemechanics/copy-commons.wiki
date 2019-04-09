The current version of org.bytemechanics.commons.string.GenericTextParserbrings the following embedded parsers:
* _java.lang.Boolean
* _java.lang.Character
* _java.lang.Short
* _java.lang.Integer
* _java.lang.Long
* _java.lang.Float
* _java.lang.Double
* _java.math.BigDecimal(with format "#,##0.0#")_
* _java.lang.String
* _java.time.LocalTime(with _java.time.DateTimeFormatter.ISO_TIME_ format)
* _java.time.LocalDate(with _java.time.DateTimeFormatter.ISO_DATE_ format)
* _java.time.LocalDateTime(with _java.time.DateTimeFormatter.ISO_DATE_TIME_ format)
* _java.lang.Enum
* _java.nio.file.Path

But feel free to create an issue to request new Java embedded parsers.