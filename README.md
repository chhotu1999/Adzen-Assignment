# Inventory & Sales API (.NET 8 · ABP · Angular)

A technical assignment: an inventory and sales management system built with ASP.NET Core on the ABP Framework, an Angular client, and Docker support.

## Demo videos
Short walkthroughs of each part are in [`Videos/`](Videos):
1. [Project overview](<Videos/1.Project Overview.mp4>)
2. [Customer API](<Videos/2.Customer API.mp4>)
3. [Product API](<Videos/3.Product API.mp4>)
4. [Stock Summary API](<Videos/4.Stock Summary API.mp4>)
5. [Sales API](<Videos/5.Sales API.mp4>)

## What it does
- **Customer API**: CRUD for customers
- **Product API**: CRUD for products
- **Sales API**: sales with master/detail line items
- **Stock Summary API**: stock movements and current stock levels per product

## Tech stack
- C#, .NET 8, ASP.NET Core Web API, ABP Framework (DDD layered architecture)
- Entity Framework Core with SQL Server, code-first migrations
- Angular 18 client, with a Dockerfile and nginx config for containerised deployment
- Swagger for API exploration

## Running locally
1. Restore the database from [`Database BackUp/`](<Database BackUp>), or run the `DbMigrator` project to create it.
2. Update the connection strings in `appsettings.json` (DbMigrator and HttpApi.Host).
3. Run `InventoryAssignment.HttpApi.Host` and open `/swagger`.
4. In `InventoryAssignment/angular`, run `npm install` then `npm start`.
