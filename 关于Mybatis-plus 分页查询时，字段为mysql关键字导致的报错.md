关于Mybatis-plus 分页查询时，字段为mysql关键字导致的报错



在使用Mybatis-plus3.4.x版本使用分页查询时，只有在某一个mapper会出现sql语句错误，

```txt
### Error querying database.  Cause: java.sql.SQLException: sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
### The error may exist in com/orbita/cloud/department_business/provider/mapper/QcContentMapper.java (best guess)
### The error may involve com.orbita.cloud.department_business.provider.mapper.QcContentMapper.selectPage_mpCount
### The error occurred while executing a query
### SQL: SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
### Cause: java.sql.SQLException: sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
; uncategorized SQLException; SQL state [null]; error code [0]; sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL; nested exception is java.sql.SQLException: sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL, dubbo version: 2.7.8, current host: 192.168.72.1

org.springframework.jdbc.UncategorizedSQLException: 
### Error querying database.  Cause: java.sql.SQLException: sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
### The error may exist in com/orbita/cloud/department_business/provider/mapper/QcContentMapper.java (best guess)
### The error may involve com.orbita.cloud.department_business.provider.mapper.QcContentMapper.selectPage_mpCount
### The error occurred while executing a query
### SQL: SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
### Cause: java.sql.SQLException: sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
; uncategorized SQLException; SQL state [null]; error code [0]; sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL; nested exception is java.sql.SQLException: sql injection violation, dbType mysql, , druid-version 1.2.1, syntax error: ERROR. pos 52, line 1, column 52, token , : SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL
```

错误原因为查询的语句中`SELECT COUNT(*) FROM (SELECT  id,displayName,values,rangType,satelliteCodes,need,check,optlock,createTime,updateTime,sort,disabled  FROM bizz_qccontent) TOTAL`,`values`、`check`均为mysql保留的关键字，将字段修改即可解决

