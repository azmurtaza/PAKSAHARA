# PAKSAHARA

PAKSAHARA is a JavaFX storefront prototype backed by MySQL. Shoppers can browse the product catalog and manage a cart. A separate admin interface covers product listings, stock, and transaction reports.

## Project layout

| Area | Start here |
| --- | --- |
| Desktop screens and styling | [JavaFX resources](src/main/resources) |
| Shopper and admin workflows | [Controllers](src/main/java/com/example/paksahara/controller) |
| Products, carts, orders, and payments | [Domain models](src/main/java/com/example/paksahara/model) |
| MySQL access | [DBUtils.java](src/main/java/com/example/paksahara/db/DBUtils.java) |

## Local development

The [Maven configuration](pom.xml) targets Java 17 and declares JavaFX and MySQL Connector/J. The source expects a local MySQL schema named `paksahara_db`.

Running a fresh checkout requires the database schema and launch wiring. The repository has no schema export, and the Maven JavaFX entry point refers to `MainApp` while the checked-in launcher is [`HelloApplication`](src/main/java/com/example/paksahara/HelloApplication.java).
