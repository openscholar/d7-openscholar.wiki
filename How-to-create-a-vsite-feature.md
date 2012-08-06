*Note: These instructions are for OpenScholar 3.0 (Drupal 7)*

1. [[Create content types|How to create a content type for a vsite feature]] and [[fields|How to create fields for a vsite feature]]
1. [[Configure content permissions|How to configure content permissions for a vsite feature]] 
1. [[Create views|How to create views for a vsite feature]] and [[view displays|How to create view displays for a vsite feature]]
1. [[Create box blocks|How to create box blocks for a vsite feature]]
1. [[Create context]] with [[view and content type conditions]]
1. Add [[reactions]] to context
1. [[Create a feature]] with all the above components
1. Add these two lines to the bottom of the info file:
   ```yaml
   spaces[types][] = og
   spaces[types][] = site
   ```

## See also
* [[Vsite features]]
* [[Anatomy of a vsite feature]]