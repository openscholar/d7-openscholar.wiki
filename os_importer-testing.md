# Testing

| App                | Reports success despite partially failed import |
|--------------------|---------------------------------------|
| Events             | x                                     |
| Classes            |                                       |
| Presentations      |                                       |
| Publications       | ?                                     |
| Feeds              | x                                     |
| Blog               |                                       |
| Class              |                                       |
| Faq                |                                       |
| Link               |                                       |
| Media_gallery      |                                       |
| News               |                                       |
| Page               |                                       |
| Person             |                                       |
| Presentation       |                                       |
| Software_project   |                                       |

# Notes

## Events

Multiple rows, 1 bad row: import incorrectly reports success of all rows (!), no roll back
Single row, 1 bad row: import incorrectly reports success of all rows (!), no rollback

## Classes

Multiple rows, 1 bad row: validation error (nothing imported)

## Presentations

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Publications

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Feeds

Import incorrectly reports success, but feeds are not displaying at host/vsite/feeds!

## Blog

Validation errors indicating malformed CSV field(s) prevent any database inserts from taking place.  

## Class

Multiple rows, 1 bad row: validation error (nothing imported)

## Faq

Multiple rows, 1 bad row: validation error (nothing imported)

## Link

Multiple rows, 1 bad row: validation error (nothing imported)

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
