```sql
CREATE OR REPLACE FUNCTION count_dept(p_deptno numeric)
  RETURNS integer
AS $$
DECLARE
  v_count integer;
  sql varchar;
BEGIN
  sql := 'SELECT count(*) FROM employees WHERE deptno = $1';
  EXECUTE sql USING v_count INTO p_deptno;
 
  RETURN v_count;
END
$$ LANGUAGE plpgsql;
 
select count_dept(10);
```