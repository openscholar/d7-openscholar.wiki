## Q: What is a vsite feature?
A [features module](http://drupal.org/project/features) with this in the info file:
```yaml
spaces[types][] = og
spaces[types][] = site
```
The `vsite` module detects these settings and allows each OS Site to enable and configure the feature on a site-by-site basis.

###See also
* [[Anatomy of a vsite feature]]