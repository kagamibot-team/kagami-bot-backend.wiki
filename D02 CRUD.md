本文档旨在帮助快速上手 `SQLAlchemy` 的数据库增删查改操作。

如有能力，建议直接阅读 [SQLAlchemy 的文档](https://docs.sqlalchemy.org/en/20/tutorial/data.html)。

## Create

### 方法1

直接构造相应对象，然后添加。

```python
award = Award(
    img_path="./data/catch/awards/5bCP5YWJ.png",
    name="小光",
    description="小光来自海兰德铁道学园。因为找不到来时的列车，只能暂时跟这些奇怪小哥待在一起了！",
    sorting_priority=0,
    level_id=4,
)
session.add(award)  # 此处数据尚在内存中
await session.commit()  # 此后数据库数据写入，数据库关闭
```

### 方法2

构造 SQL 语句

```python
query = insert(Award).values(
    img_path="./data/catch/awards/5bCP5YWJ.png",
    name="小光",
    description="小光来自海兰德铁道学园。因为找不到来时的列车，只能暂时跟这些奇怪小哥待在一起了！",
    sorting_priority=0,
    level_id=4,
)
await session.execute(query)  # 此处数据尚在内存中
await session.commit()  # 此后数据库数据写入，数据库关闭
```

## Read

不推荐读取整个表，一没有 Type Hinting，二会占用巨大多性能和时间。

```python
query = select(Award).filter(Award.name=="小光")
result = (await session.execute(query)).scalar_one_or_none()
logger.info("小光的描述：" + result.description)
```

推荐只取需要的列：

```python
query = (
    select(Award.data_id, Award.name)
    .join(Level, Level.data_id == Award.level_id)
    .join(LevelAltName, LevelAltName.level_id == Level.data_id)
    .filter(LevelAltName.name == "一星")
)
results = (await session.execute(query)).tuples()

for aid, name in results:
    logger.info("一星小哥之「{1}」，ID={0}".format(aid, name))
```

## Update

### 方法1（不推荐）

在前面 Read 部分拿到整个表以后，更新其中的数据：

```python
query = select(Award).filter(Award.name=="小光")
result = (await session.execute(query)).scalar_one_or_none()

if result is not None:
    result.description = "小光来自海兰德铁道学园。因为找不到来时的列车，只能暂时跟这些奇怪小哥待在一起了！"

await session.commit()
```

### 方法2

构造 SQL 语句更改数据：

```python
query = (
    update(Award)
    .where(Award.name == "小光")
    .values(description="小光来自海兰德铁道学园。因为找不到来时的列车，只能暂时跟这些奇怪小哥待在一起了！")
)
await session.execute(query)
await session.commit()
```

## Delete

### 方法1（不推荐）

在前面 Read 部分拿到整个表以后，删除它：

```python
query = select(Award).filter(Award.name=="小光")
result = (await session.execute(query)).scalar_one_or_none()

if result is not None:
    await session.delete(result)

await session.commit()
```

### 方法2

构造 SQL 语句删除行：

```python
query = delete(Award).where(Award.name == "小光")
await session.execute(query)
await session.commit()
```
