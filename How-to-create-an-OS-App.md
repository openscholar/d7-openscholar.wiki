*Note: These instructions are for OpenScholar 3.0 (Drupal 7)*

After you have [[installed|install]] OpenScholar:

1. [[Create content types|How to create a content type for an OS App]] and [[fields|How to create fields for an OS App]]
1. [[Configure content permissions|How to configure content permissions for an OS App]] 
1. [[Create views|How to create views for an OS App]] and [[view displays|How to create view displays for an OS App]]
1. [[Create box blocks|How to create box blocks for an OS App]]
1. [[Create context|How to create a context for an OS App]] with [[view and content type conditions|How to add conditions to an OS App context]]
1. Add [[reactions|How to add reactions to an OS App context]] to context
1. [[Create a Features module|How to create an OS App feature module]]
1. Add [[all the above components and some variables|OS App Features components]].
1. Add these two lines to the bottom of the info file:
   ```yaml
   spaces[types][] = og
   spaces[types][] = site
   ```

## See also
* [[OS Apps]]
* [[OS App Features components]]