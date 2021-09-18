### user
|     column|    datatype|          default|PK|NN|UQ|FK|AI|UN|
|-----------|------------|-----------------|--|--|--|--|--|--|
|         id|         int|                 | o| o|  |  | o| o|
|       name| varchar(64)|                 |  | o|  |  |  |  |
|      email|varchar(255)|                 |  | o|  |  |  |  |
|update_time|   timestamp|current_timestamp|  | o|  |  |  |  |
|create_time|   timestamp|current_timestamp|  | o|  |  |  |  |

### note
|     column|            datatype|          default|PK|NN|UQ|     FK|AI|UN|
|-----------|--------------------|-----------------|--|--|--|-------|--|--|
|         id|                 int|                 | o| o|  |       | o| o|
|    user_id|                 int|                 | o| o|  |user.id|  | o|
|      title|        varchar(255)|                 |  | o|  |       |  |  |
|    content|                text|                 |  | o|  |       |  |  |
|     status|enum(active,trashed)|           active|  | o|  |       |  |  |
|update_time|           timestamp|current_timestamp|  | o|  |       |  |  |
|create_time|           timestamp|current_timestamp|  | o|  |       |  |  |

### folder
|     column|            datatype|          default|PK|NN|UQ|     FK|AI|UN|
|-----------|--------------------|-----------------|--|--|--|-------|--|--|
|         id|                 int|                 | o| o|  |       | o| o|
|    user_id|                 int|                 | o| o|  |user.id|  | o|
|       name|        varchar(255)|                 |  | o|  |       |  |  |
|     status|enum(active,trashed)|           active|  | o|  |       |  |  |
|update_time|           timestamp|current_timestamp|  | o|  |       |  |  |
|create_time|           timestamp|current_timestamp|  | o|  |       |  |  |

### template
|     column| datatype|          default|PK|NN|UQ|FK|AI|UN|
|-----------|---------|-----------------|--|--|--|--|--|--|
|           |         |                 |  |  |  |  |  |  |
|update_time|timestamp|current_timestamp|  | o|  |  |  |  |
|create_time|timestamp|current_timestamp|  | o|  |  |  |  |