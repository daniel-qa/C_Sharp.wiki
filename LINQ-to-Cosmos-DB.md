

```
SELECT c.id, c.schoolId 
FROM c 
WHERE c.schoolId IN ('school001','school002','school003')
AND ARRAY_CONTAINS(c.roles, 'admin')

```