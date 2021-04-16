# Drupal
The Drupal part consists of a standard Drupal installation with web services and jsonapi modules enabled. A contributed module called [Decoupled Router](https://www.drupal.org/project/decoupled_router) is used to resolve every URL from the JavaScript side. The Decoupled router module returns relevant information (Entity type, bundle, alias, etc) about any Drupal route. This is so that we can use Drupal routes themselves rather than re-doing the routing part in the JS side.

An overview of this whole thing works can read [here](https://abh.ai/blog/simple-and-fast-headless-drupal-8-solution-acephalous).

#JavaScript