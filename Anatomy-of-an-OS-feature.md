## Getting Started
1. Install OpenScholar
2. Create your OS Site
3. Navigate to *Site Building > Features* (/MYSITE/cp/build/features)

## All OS features are features modules
OpenScholar uses [features modules](http://drupal.org/project/features) for a lot of things, but "OS Features" is the subset of these features that OS site admins see on the *Site Building > Features* page.

## Not all features modules are OS features
OS features are distinguished by two lines in their .info files:
```yaml
spaces[types][] = og
spaces[types][] = site
```