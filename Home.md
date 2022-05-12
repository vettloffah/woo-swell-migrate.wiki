For documentation, view the [README](https://github.com/vettloffah/woo-swell-migrate#readme).

### Roadmap
Coming in the future:
- Add `orders` migration
- Add features to import `products` and other objects using `/:batch` endpoint to speed things up for large data sets.

### Release notes:

##### V 1.1.0 - May 12 2022
**New Features**
- Added customers / accounts migrating features.

**Bug Fixes**
- Calculate accurate total pagination pages count from swell in `getAllPagesSwell()`.
- Product create / update now correctly setting `stock_level` property.


