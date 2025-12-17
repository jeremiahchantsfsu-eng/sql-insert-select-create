## Coding in SQL database




## Skill #1 demonstrated: Making CREATE tables
1. Zip table 
CREATE TABLE ZIP (
    ZipCode INT PRIMARY KEY,
    City VARCHAR(50),
    State CHAR(2)
);



2. Investor table
CREATE TABLE Investor (
    InvestorID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    StreetAddress VARCHAR(100),
    ZipCode INT FOREIGN KEY REFERENCES ZIP(ZipCode)
);

3. Portfolio table
CREATE TABLE Portfolio (
    PortfolioID CHAR(4) PRIMARY KEY,
    AmountInStocks DECIMAL(10,2),
    AmountInBonds DECIMAL(10,2),
    AmountInMutualFunds DECIMAL(10,2),
    InvestorID INT FOREIGN KEY REFERENCES Investor(InvestorID),
    PurchaseDate DATE,
    SaleDate DATE NULL
);

## Skill #2 demonstrating INSERT STATEMENTS in SQL Server
4. insert into zip
INSERT INTO ZIP (ZipCode, City, State) VALUES
(32300, 'Tallahassee', 'FL'),
(32306, 'Quincy', 'FL'),
(32309, 'Tallahassee', 'FL'),
(45234, 'Fayetteville', 'NC'),
(72701, 'Fayetteville', 'AR'),
(72702, 'Fayetteville', 'AR'),
(90505, 'Torrance', 'CA');

5. Insert into investor
INSERT INTO Investor (InvestorID, FirstName, LastName, StreetAddress, ZipCode) VALUES
(1234, 'Ashley', 'Bush', '101 Smart Way', 32306),
(1235, 'Ken', 'Armstrong', '108 Smart Way', 32306),
(1236, 'Ashley', 'Brown', '176 Hartford Dr', 32309),
(1237, 'Deb', 'Armstrong', '3724 Clinton Ave', 72701),
(1238, 'Ken', 'Armstrong', '3724 Clinton Ave', 45234),
(1239, 'Sam', 'Cotton', '239 W 228th St', 90505),
(1240, 'Zeus', 'Armstrong', '3724 Clinton Ave', 72701);

6. Insert into portfolio
INSERT INTO Portfolio (PortfolioID, AmountInStocks, AmountInBonds, AmountInMutualFunds, InvestorID, PurchaseDate, SaleDate) VALUES
('A100', 100, 150, 300, 1234, '2024-07-03', '2025-08-15'),
('A101', 100, 100, 350, 1235, '2025-07-03', NULL),
('A102', 150, 150, 100, 1236, '2025-10-25', NULL),
('A103', 150, 300, 0, 1237, '2024-10-17', '2025-07-15'),
('A104', 200, 200, 100, 1237, '2025-06-01', NULL),
('A105', 200, 200, 100, 1240, '2025-06-01', NULL);

## Skill #3 Using my newly created TABLES to answer commands from the user

1. First name, last name, and street address of Investor #1240
SELECT FirstName, LastName, StreetAddress
FROM Investor
WHERE InvestorID = 1240;
 FirstName	LastName	StreetAddress
Zeus	Armstrong	3724 Clinton Ave

2. Change Ashley Brown’s street from Hartford Dr to Hartford Lane and show updated info
UPDATE Investor
SET StreetAddress = '176 Hartford Lane'
WHERE FirstName = 'Ashley' AND LastName = 'Brown';

SELECT * FROM Investor
WHERE FirstName = 'Ashley' AND LastName = 'Brown';
InvestorID	FirstName	LastName	StreetAddress	ZipCode
1236	Ashley	Brown	176 Hartford Lane	32309

3. Active Portfolios (SaleDate IS NULL)
SELECT PortfolioID, PurchaseDate
FROM Portfolio
WHERE SaleDate IS NULL;
PortfolioID	PurchaseDate
A101	2025-07-03
A102	2025-10-25
A104	2025-06-01
A105	2025-06-01

4. How many portfolios have been sold off?
SELECT COUNT(*) AS SoldPortfolios
FROM Portfolio
WHERE SaleDate IS NOT NULL;
SoldPortfolios
2

5. List investors’ name and full address (ordered by First then Last name)
SELECT FirstName, LastName,
       StreetAddress + ', ' + City + ', ' + State + ' ' + CAST(Investor.ZipCode AS VARCHAR) AS FullAddress
FROM Investor
JOIN ZIP ON Investor.ZipCode = ZIP.ZipCode
ORDER BY FirstName, LastName;

FirstName	LastName	FullAddress
Ashley	Brown	176 Hartford Lane, Tallahassee, FL 32309
Ashley	Bush	101 Smart Way, Quincy, FL 32306
Deb	Armstrong	3724 Clinton Ave, Fayetteville, AR 72701
Ken	Armstrong	3724 Clinton Ave, Fayetteville, NC 45234
Ken	Armstrong	108 Smart Way, Quincy, FL 32306
Sam	Cotton	239 W 228th St, Torrance, CA 90505
Zeus	Armstrong	3724 Clinton Ave, Fayetteville, AR 72701

6. Each investor’s investments before 01/01/2025
SELECT i.LastName, i.FirstName,
       p.AmountInStocks AS Stocks,
       p.AmountInBonds AS Bonds,
       p.AmountInMutualFunds AS MutualFunds
FROM Investor i
JOIN Portfolio p ON i.InvestorID = p.InvestorID
WHERE p.PurchaseDate < '2025-01-01';
LastName	FirstName	Stocks	Bonds	MutualFunds
Bush	Ashley	100.00	150.00	300.00
Armstrong	Deb	150.00	300.00	0.00

7. Total $ amount of bonds held by investors that live in AR
SELECT SUM(p.AmountInBonds) AS TotalBonds_AR
FROM Portfolio p
JOIN Investor i ON p.InvestorID = i.InvestorID
JOIN ZIP z ON i.ZipCode = z.ZipCode
WHERE z.State = 'AR';
TotalBonds_AR
700.00

8. $ amount of stocks, bonds, and mutual funds held by investors in each state
SELECT z.State,
       SUM(p.AmountInStocks) AS TotalStocks,
       SUM(p.AmountInBonds) AS TotalBonds,
       SUM(p.AmountInMutualFunds) AS TotalMutualFunds
FROM Portfolio p
JOIN Investor i ON p.InvestorID = i.InvestorID
JOIN ZIP z ON i.ZipCode = z.ZipCode
GROUP BY z.State;
State	TotalStocks	TotalBonds	TotalMutualFunds
AR	550.00	700.00	200.00
FL	350.00	400.00	750.00

9. How many days was portfolio A103 held by the investor?
SELECT PortfolioID,
       DATEDIFF(DAY, PurchaseDate, SaleDate) AS DaysHeld
FROM Portfolio
WHERE PortfolioID = 'A103';
PortfolioID	DaysHeld
A103	271

10. Investors with > $135 in mutual funds in AR or NC
SELECT p.PortfolioID,
       i.FirstName + ' ' + i.LastName AS FullName,
       z.City
FROM Portfolio p
JOIN Investor i ON p.InvestorID = i.InvestorID
JOIN ZIP z ON i.ZipCode = z.ZipCode
WHERE p.AmountInMutualFunds > 135
  AND z.State IN ('AR', 'NC');
  nothing
