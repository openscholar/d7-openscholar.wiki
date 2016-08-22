# Testing




| os-importer type | Date validation | Extended ASCII | Required field empty | max_filesize overflow | File attachment       |
|------------------|-----------------|----------------|----------------------|-----------------------|-----------------------|
| Blog             | fail            | pass           | pass                 | pass                  |                       |
| Event            | fail            | pass           | pass                 | pass                  |                       |
| Publication      | ?               | ?              | ?                    | ?                     |                       |
| Classes          | pass            |                | pass                 | pass                  | fail                  |
| Presentations    | pass            | pass           | pass                 | pass                  |                       |
| Feeds            |                 |                |                      |                       |                       |
| Blog             | n/a             | pass           | pass                 | pass                  |                       |
| Class            | n/a             | pass           | pass                 | pass                  |                       |
| Faq              | n/a             | pass           | pass                 | pass                  |                       |
| Link             | n/a             | pass           | pass                 | pass                  |                       |
| Media_gallery    | n/a             | pass           | pass                 | pass                  |                       |
| News             |                 | pass           | pass                 | pass                  |                       |
| Page             | n/a             | pass           | pass                 | pass                  |                       |
| Person           | n/a             |                |                      |                       |                       |
| Presentation     | n/a             | pass           | pass                 | pass                  |                       |
| Software_project | n/a             | pass           | pass                 | pass                  |                       |



- *Pass* = validation performed, no partial import failure
- *Fail* = No validation performed, or possible partial import failure
- *Extended ASCII* = € ‚ ƒ „ … † ‡ ˆ ‰ Š ‹ Œ Ž ‘ ’ “ ” • – — ˜ ™ š › œ ž Ÿ ¡ ¢ £ ¤ ¥ ¦ § ¨ © ª « ¬ ® ¯ ° ± ² ³ ´ µ ¶ · ¸ ¹ º » ¼ ½ ¾ ¿ À Á Â Ã Ä Å Æ Ç È É Ê Ë Ì Í Î Ï Ð Ñ Ò Ó Ô Õ Ö × Ø Ù Ú Û Ü Ý Þ ß à á â ã ä å æ ç è é ê ë ì í î ï ð ñ ò ó ô õ ö ÷ ø ù ú û ü ý þ ÿ

# Notes

## Events

Multiple rows, 1 bad row: import incorrectly reports success of all rows (!), no roll back
Single row, 1 bad row: import incorrectly reports success of all rows (!), no rollback

## Classes

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Presentations

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Publications

Need templates for testing.

## Feeds

Import incorrectly reports success, but reportedly imported feeds are not displaying at `host/vsite/feeds`.

## Blog

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Class

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Faq

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Link

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Media_gallery

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## News

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Page

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Person

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Presentation

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Software_project

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  