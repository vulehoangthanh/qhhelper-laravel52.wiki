```
{
  //Order By
  "order_by": {
    field_key: "asc", // asc|desc
  }
  //Search Query
  "s": {
  	field_key: "field_value",
  }
  "with": {
    "relationName_1", "relationName_2"
  },
  "has": {
    0: "relation_table",
    relation_table: {
      operator: "=", // =|>=|<=|>
      value: 1 //Number
    }
  },
  "where_has": {
   relationName: {field_key: "field_value"}
 },
 "where_has_in": {
   relationName: {fieldKey: "field_value"}, // Query Posts Table where_has_in : {tags: {"tags.id": "1,2,3"}}
 }
 "where_raw": "1 GROUP BY YEAR(start_date), MONTH(start_date)",
 "select_raw": "SUM(price) as total_sales"
 "group_by":""
 "having_raw":"total_sales > 2500",
 "view": "pagination", // pagination | simple_pagination | report (Khi dung voi report thi khuyen khich phai co group by)
}
```