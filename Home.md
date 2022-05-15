For documentation, view the [README](https://github.com/vettloffah/woo-swell-migrate#readme).

### Roadmap
- Add features to import `products` and other objects using `/:batch` endpoint to speed things up for large data sets.
- Migrate shipment records and tie them to orders.
- Support for migrating subscriptions should be included. If anyone wants to contribute this part that would be great.

### Release notes:

##### V 1.2.0 - May 14 2022
**New Features**
- Added order migrating features.
- Increased API calls to 100 records per page by default.

##### V 1.1.0 - May 12 2022
**New Features**
- Added customers / accounts migrating features.

**Bug Fixes**
- Calculate accurate total pagination pages count from swell in `getAllPagesSwell()`.
- Product create / update now correctly setting `stock_level` property.


