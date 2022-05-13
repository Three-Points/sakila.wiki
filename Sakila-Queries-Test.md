> Note. If you don't have on the database, you can follow this [page](https://github.com/Three-Points/sakila/wiki/Home)

Once the database has been configured and initialized, you can query next statements:

**Get All Film Scheme Records**

```sql
SELECT * FROM sakila.film;
```

<img src="https://github.com/Three-Points/sakila/blob/development/project/assets/all-films.png" alt="All Film Scheme Records" />

**Get All Rentals with am Inventory**

```sql
select rental_id from sakila.rental where inventory_id = 1
```

<img src="https://github.com/Three-Points/sakila/blob/development/project/assets/rental-inventory.png" alt="Get All Rentals with am Inventory" />
