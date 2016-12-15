Materiały wstępne: [uczę się](http://smurf.mimuw.edu.pl/uczesie/?q=bazy_1)

[Tryit Editor](http://www.w3schools.com/sql/trysql.asp?filename=trysql_select_all)

## Zadania domowe

### Wzór

```sql
  SELECT * FROM wypadki; (AN)
```

### Formuła 1

a)

```sql
  SELECT "Rok", "GrandPrix", "Wyniki"."Punkty" FROM "Wyniki", "Wyscigi", "Kierowcy" WHERE "Wyscigi"."Id_wyscigu" = "Wyniki"."Id_wyscigu" AND "Wyniki"."Id_kierowcy" = "Kierowcy"."Id_kierowcy" AND "Kierowcy"."Imie" = 'Robert' ORDER BY "Wyniki"."Punkty"; (KM)
```

b)

```sql
  SELECT "GrandPrix", COUNT( 'GrandPrix' ) AS "ile" FROM "Wyscigi" GROUP BY "GrandPrix" ORDER BY "ile"; (KM)
```

c)

```sql
  SELECT "Kierowcy"."Imie", "Kierowcy"."Nazwisko", "Wyscigi"."Rok", SUM( CAST( "Wyniki"."Punkty" AS INTEGER ) ) AS "point" FROM "Kierowcy", "Wyniki", "Wyscigi" WHERE "Wyniki"."Id_wyscigu" = "Wyscigi"."Id_wyscigu" AND "Wyniki"."Id_kierowcy" = "Kierowcy"."Id_kierowcy" AND ( "Wyscigi"."Rok" = '2000' OR "Wyscigi"."Rok" = '2006' OR "Wyscigi"."Rok" = '2012' ) GROUP BY "Kierowcy"."Imie", "Kierowcy"."Nazwisko", "Wyscigi"."Rok" ORDER BY "point" DESC; (KM)
```

d)

```sql
  SELECT "Kraj", COUNT( "Kierowcy"."Kraj" ) AS "ile" FROM "Kierowcy", "Wyniki", "Wyscigi" WHERE "Wyniki"."Id_kierowcy" = "Kierowcy"."Id_kierowcy" AND "Wyscigi"."Rok" = '2012' AND "Wyniki"."Id_wyscigu" = "Wyscigi"."Id_wyscigu" GROUP BY "Kraj" ORDER BY "ile"; (KM)
```