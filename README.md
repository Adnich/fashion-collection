# Fashion Collection

Fashion Collection is a small Spring Boot and Thymeleaf application for browsing demo fashion brands and their products. Its one-to-many brand-to-product relationship is modelled in Java and loaded from in-memory fixture data.

![Fashion Collection brand list with sample data](docs/screenshots/brand-list.png)

## Application routes

| Route | Behaviour |
| --- | --- |
| `/brands` | Lists brands with links to their products and price summaries |
| `/products/{brandId}` | Lists products for a selected brand |
| `/brands/action/{id}` | Displays the mean product price for a selected brand |

`AppController` selects Thymeleaf templates, `DemoData` supplies records and `Brand` and `Product` hold the domain data. The project uses Java 17 and Spring Boot 3.5.7. It runs without a database, authentication or external API.

## Build and run

Use JDK 17 or later and Maven. From the repo root:

```sh
mvn -f fashioncollection/pom.xml clean verify
mvn -f fashioncollection/pom.xml spring-boot:run
```

Open [the brand list](http://localhost:8080/brands). The existing Spring Boot test checks application context startup.

## Team

Developed by Adna Kargić and Asja Kadrić as an academic project.
