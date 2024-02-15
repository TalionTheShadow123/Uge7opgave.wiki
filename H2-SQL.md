# SQL

## Stored Procedures  
Et Stored Procedure er en gruppe statements kombineret under et navn, ligesom en Method i C# bliver det compilet og kan bruges igen og igen
```sql
CREATE PROCEDURE SelectAllCustomers @City nvarchar(30)
AS
SELECT * FROM Customers WHERE City = @City
GO;
```