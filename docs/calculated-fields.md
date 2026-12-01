# Tableau calculated fields

The following formulas reflect the uploaded workbook, with readable field names substituted for Tableau's internal calculation IDs.

## Total Employees
```
COUNTD([EmployeeNumber])
```

## Attrition Count
```
COUNTD(IF [Attrition] = "Yes" THEN [EmployeeNumber] END)
```

## Attrition Rate
```
[Attrition Count] / [Total Employees]
```
Format as a percentage.

## Active Employees
```
[Total Employees] - [Attrition Count]
```

## Age Group
```
IF [Age] <= 25 THEN "18-25"
ELSEIF [Age] <= 35 THEN "26-35"
ELSEIF [Age] <= 45 THEN "36-45"
ELSEIF [Age] <= 55 THEN "46-55"
ELSE "56+"
END
```

## Monthly Income Group
```
IF [MonthlyIncome] < 3000 THEN "01. Below 3K"
ELSEIF [MonthlyIncome] < 6000 THEN "02. 3K - 6K"
ELSEIF [MonthlyIncome] < 10000 THEN "03. 6K - 10K"
ELSEIF [MonthlyIncome] < 15000 THEN "04. 10K - 15K"
ELSE "05. 15K and Above"
END
```
