*Note: These instructions are for OpenScholar 3.0 (Drupal 7)*

1. [[Create content types|How to create a content type for a vsite feature]] and [[fields|How to create fields for a vsite feature]]
1. [[Configure content permissions settings|How to configure content permissions for a vsite feature]] for the new content types & fields.
1. Create views and view displays
1. Create box blocks
1. Create context with view and content type conditions
1. Add _Blocks_ reactions to context
1. Create a feature with name OS Things and all the above components
1. Add these two lines to the bottom of the info file:
   ```yaml
   spaces[types][] = og
   spaces[types][] = site
   ```

## See also
* [[Vsite features]]
* [[Anatomy of a vsite feature]]