### user
|     column|    datatype|          default|PK|NN|UQ|FK|AI|UN|
|-----------|------------|-----------------|--|--|--|--|--|--|
|         id|         int|                 | o| o|  |  | o| o|
|       name| varchar(64)|                 |  | o|  |  |  |  |
|      email|varchar(255)|                 |  | o| o|  |  |  |
|update_time|   timestamp|current_timestamp|  | o|  |  |  |  |
|create_time|   timestamp|current_timestamp|  | o|  |  |  |  |

### note
|     column|            datatype|          default|PK|NN|UQ|     FK|AI|UN|
|-----------|--------------------|-----------------|--|--|--|-------|--|--|
|         id|                 int|                 | o| o|  |       | o| o|
|    user_id|                 int|                 |  | o|  |user.id|  | o|
|      title|        varchar(255)|                 |  | o|  |       |  |  |
|    content|                text|                 |  | o|  |       |  |  |
|     status|enum(active,trashed)|           active|  | o|  |       |  |  |
|update_time|           timestamp|current_timestamp|  | o|  |       |  |  |
|create_time|           timestamp|current_timestamp|  | o|  |       |  |  |

### folder
|     column|            datatype|          default|PK|NN|UQ|     FK|AI|UN|
|-----------|--------------------|-----------------|--|--|--|-------|--|--|
|         id|                 int|                 | o| o|  |       | o| o|
|    user_id|                 int|                 |  | o|  |user.id|  | o|
|       name|        varchar(255)|                 |  | o|  |       |  |  |
|update_time|           timestamp|current_timestamp|  | o|  |       |  |  |
|create_time|           timestamp|current_timestamp|  | o|  |       |  |  |

### comment
|     column| datatype|          default|PK|NN|UQ|     FK|AI|UN|
|-----------|---------|-----------------|--|--|--|-------|--|--|
|         id|      int|                 | o| o|  |       | o| o|
|    note_id|      int|                 | o| o|  |note.id|  | o|
|    user_id|      int|                 | o| o|  |user.id|  | o|
|    content|     text|                 |  | o|  |       |  |  |
|update_time|timestamp|current_timestamp|  | o|  |       |  |  |
|create_time|timestamp|current_timestamp|  | o|  |       |  |  |

### authority
|     column|        datatype|          default|PK|NN|UQ|     FK|AI|UN|
|-----------|----------------|-----------------|--|--|--|-------|--|--|
|    note_id|             int|                 | o| o|  |note.id|  | o|
|    user_id|             int|                 | o| o|  |user.id|  | o|
|  authority|enum(read,write)|             read|  | o|  |       |  |  |
|update_time|       timestamp|current_timestamp|  | o|  |       |  |  |
|create_time|       timestamp|current_timestamp|  | o|  |       |  |  |

### relay_folders
|          column|            datatype|          default|PK|NN|UQ|       FK|AI|UN|
|----------------|--------------------|-----------------|--|--|--|---------|--|--|
|       folder_id|                 int|                 | o| o|  |folder.id|  | o|
|parent_folder_id|                 int|                 |  | o|  |folder.id|  | o|
|     update_time|           timestamp|current_timestamp|  | o|  |         |  |  |
|     create_time|           timestamp|current_timestamp|  | o|  |         |  |  |

### relay_note_folder
|          column|            datatype|          default|PK|NN|UQ|       FK|AI|UN|
|----------------|--------------------|-----------------|--|--|--|---------|--|--|
|         note_id|                 int|                 | o| o|  |  note.id|  | o|
|parent_folder_id|                 int|                 |  | o|  |folder.id|  | o|
|     update_time|           timestamp|current_timestamp|  | o|  |         |  |  |
|     create_time|           timestamp|current_timestamp|  | o|  |         |  |  |
