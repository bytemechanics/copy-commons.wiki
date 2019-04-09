The current version of org.bytemechanics.commons.string.GenericTextParser.java brings the following embedded parsers:
* _java.lang.Boolean.class_
* _java.lang.Character.class_
* _java.lang.Short.class_
* _java.lang.Integer.class_
* _java.lang.Long.class_
* _java.lang.Float.class_
* _java.lang.Double.class_
* _java.math.BigDecimal.class (with format "#,##0.0#")_
* _java.lang.String.class_
* _java.time.LocalTime.class_ (with _java.time.DateTimeFormatter.ISO_TIME_ format)
* _java.time.LocalDate.class_ (with _java.time.DateTimeFormatter.ISO_DATE_ format)
* _java.time.LocalDateTime.class_ (with _java.time.DateTimeFormatter.ISO_DATE_TIME_ format)
* _java.lang.Enum.class_
* _java.nio.file.Path.class_

But feel free to create an issue to request new Java embedded parsers.