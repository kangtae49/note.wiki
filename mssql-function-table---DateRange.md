```
USE [dev]
GO

/****** Object:  UserDefinedFunction [dbo].[DateRange]    Script Date: 2019-01-05 오후 11:31:48 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE FUNCTION [dbo].[DateRange]
(     
      @Increment              CHAR(1),
      @StartDate              DATETIME,
      @EndDate                DATETIME
)
RETURNS  
@SelectedRange    TABLE 
(IndividualDate DATETIME)
AS 
BEGIN
      ;WITH cteRange (DateRange) AS (
            SELECT @StartDate
            UNION ALL
            SELECT 
                  CASE
                        WHEN @Increment = 'd' THEN DATEADD(dd, 1, DateRange)
                        WHEN @Increment = 'w' THEN DATEADD(ww, 1, DateRange)
                        WHEN @Increment = 'm' THEN DATEADD(mm, 1, DateRange)
                  END
            FROM cteRange
            WHERE DateRange <= 
                  CASE
                        WHEN @Increment = 'd' THEN DATEADD(dd, -1, @EndDate)
                        WHEN @Increment = 'w' THEN DATEADD(ww, -1, @EndDate)
                        WHEN @Increment = 'm' THEN DATEADD(mm, -1, @EndDate)
                  END)
          
      INSERT INTO @SelectedRange (IndividualDate)
      SELECT DateRange
      FROM cteRange
      OPTION (MAXRECURSION 3660);
      RETURN
END
GO
```

```
SELECT IndividualDate FROM DateRange('d', '11/01/2012', '11/10/2012')
```
```
IndividualDate
-----------------------
2012-11-01 00:00:00.000
2012-11-02 00:00:00.000
2012-11-03 00:00:00.000
2012-11-04 00:00:00.000
2012-11-05 00:00:00.000
2012-11-06 00:00:00.000
2012-11-07 00:00:00.000
2012-11-08 00:00:00.000
2012-11-09 00:00:00.000
2012-11-10 00:00:00.000
```