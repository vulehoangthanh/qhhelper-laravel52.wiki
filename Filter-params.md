`
/**
 * @api  {NULL} NULL Filter Document
 * @apiGroup Filter
 * @apiParamExample {json} :
 * {
 *   "s": {
 *	   field_key: "field_value",
 *   }
 *   "with": {
 *     "relationName_1", "relationName_2"
 *   },
 *   "has": {
 *     0: "relation_table",
 *     relation_table: {
 *       operator: "=", // =|>=|<=|>
 *       value: 1 //Number
 *     }
 *   },
 *   "where_has": {
 *    relationName: {field_key: "field_value"}
 *  },
 *  "where_raw": "1 GROUP BY YEAR(start_date), MONTH(start_date)",
 *  "select_raw": "SUM(price) as total_sales"
 *  "group_by":""
 *  "having_raw":"total_sales > 2500",
 *  "view": "pagination", // pagination | simple_pagination | report (Khi dung voi report thi khuyen khich phai co group by)
 * }
 */

`