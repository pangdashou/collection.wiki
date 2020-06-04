### sql4es开源组件

https://github.com/NLPchina/elasticsearch-sql

### 查询示例

```json
{
  "size":10,
  "_source": ["osm_distribute_no","osm_warehouse_no", "osm_outbound_no", "osm_create_time"], 
  "query":{
    "bool": {
      "filter":[
        {"term":{"osm_distribute_no":"6"}},
        {"term":{"osm_warehouse_no":"50"}},
        {
          "range":{
            "osm_create_time":{
              "gte":1590336625000
            }
          }
        }
      ]       
    }
  }
}
```



### distinct

```sql
SELECT DISTINCT(user_id) FROM table WHERE user_id_type = 3;
```

```json
{
  "query": {
    "term": {
      "user_id_type": 3
    }
  },
  "collapse": {
    "field": "user_id"
  }
}
```

### count + distinct

```sql
SELECT COUNT(DISTINCT(user_id)) FROM table WHERE user_id_type = 3;
```

```json
{
  "query": {
    "term": {
      "user_id_type": 3
    }
  },
  "aggs": {
    "count": {
      "cardinality": {
        "field": "user_id"
      }
    }
  }
}
```

### count + group by

```sql
SELECT COUNT(user_id) FROM table GROUP BY user_id_type;
```

```json
{
  "aggs": {
    "user_type": {
      "terms": {
        "field": "user_id_type"
      }
    }
  }
}
```

### count + distinct + group by

```sql
SELECT COUNT(DISTINCT(user_id)) FROM table GROUP BY user_id_type;
```

```json
{
  "aggs": {
    "user_type": {
      "terms": {
        "field": "user_id_type"
      },
      "aggs": {
        "count": {
          "cardinality": {
            "field": "user_id"
          }
        }
      }
    }
  }
}
```

```json
{
  ...
  "hits": {
    ...
  },
  "aggregations": {
    "user_type": {
      ...
      "buckets": [
        {
          "key": 4,
          "doc_count": 1220, //去重前数据1220条
          "count": {
            "value": 276 //去重后数据276条
          }
        },
        {
          "key": 3,
          "doc_count": 488, //去重前数据488条
          "count": {
            "value": 121 //去重后数据121条
          }
        }
      ]
    }
  }
}
```

### 数据迁移

```json
POST _reindex?slices=分片数&refresh
{
  "source": {
    "index": "order_status_vs_shipment_m_bak",
    "type": "order_status_vs_shipment_m"
  },
  "dest": {
    "index": "order_status_vs_shipment_m_202006",
    "type": "order_status_vs_shipment_m"
  }
}
GET /_tasks
GET /_tasks/<task_id>
返回指定的任务信息。task_id格式为node_id:task_number。
POST _tasks/<task_id>/_cancel

```

### 修改刷新间隔和日志异步

```json
PUT /my_index/_settings
{
	"index.translog.durability": "async",
    "refresh_interval": "30s"
}
```



