# 数据库复习指南（结合你的 SQL 命令整理版）

> 这份笔记不是单纯“讲概念”，而是**结合你已经写过的 SQL 命令**来整理的。  
> 适合零基础复习、期末前速看、或者做开卷考试资料。

---

## 目录

1. 数据库最核心的整体认识  
2. 你这份 SQL 里出现过的命令总览  
3. DDL：数据库、表、字段、约束  
4. DML：插入、修改、删除  
5. SELECT：查询的所有常见写法  
6. 聚合、分组、排序、分页  
7. 连接查询与子查询  
8. 视图（VIEW）  
9. 索引（INDEX）  
10. 用户变量、系统函数、表达式  
11. 存储过程（PROCEDURE）  
12. 函数（FUNCTION）  
13. 触发器（TRIGGER）  
14. 你这份 SQL 里值得特别注意的几个点  
15. 考试前速背版  
16. 自测题清单

---

# 1. 数据库最核心的整体认识

数据库这门课，最重要的是先把下面几个概念分清楚：

- **数据库（Database）**：装表的地方。
- **表（Table）**：数据的组织形式，像 Excel 表格。
- **行（Row / Record）**：一条记录。
- **列（Column / Field）**：一个字段。
- **主键（Primary Key）**：唯一标识一条记录，不能重复，不能空。
- **外键（Foreign Key）**：表示表与表之间的联系。
- **约束（Constraint）**：限制数据合法性，比如不能空、不能重复、范围必须正确。
- **视图（View）**：把查询结果“封装成一张虚拟表”。
- **索引（Index）**：提高查询速度。
- **存储过程（Procedure）**：封装一段可重复执行的 SQL 流程。
- **函数（Function）**：像函数一样输入参数，返回一个值。
- **触发器（Trigger）**：在增删改发生时自动执行。

你写过的 SQL，基本已经把这几个核心模块都练到了。

---

# 2. 你这份 SQL 里出现过的命令总览

从你的文件来看，主要覆盖了这些内容：

- 数据库管理：`CREATE DATABASE`、`SHOW DATABASES`、`USE`、`SELECT DATABASE()`
- 表管理：`CREATE TABLE`、`RENAME TABLE`、`ALTER TABLE`、`DROP TABLE`
- 查看结构：`DESC`、`SHOW CREATE TABLE`、`SHOW TABLES`
- 数据操作：`INSERT`、`UPDATE`、`DELETE`
- 查询：`SELECT`、`WHERE`、`ORDER BY`、`LIMIT`、`DISTINCT`
- 条件判断：`BETWEEN`、`IN`、`LIKE`、`IS NULL`、`CASE`、`IF`
- 分组统计：`GROUP BY`、`HAVING`、聚合函数
- 连接查询：`JOIN`、`NATURAL JOIN`、`CROSS JOIN`
- 子查询：嵌套 `SELECT`
- 视图：`CREATE VIEW`
- 索引：`CREATE INDEX`、`DROP INDEX`
- 变量：`@变量`
- 存储过程：`CREATE PROCEDURE`、`CALL`
- 函数：`CREATE FUNCTION`
- 触发器：`CREATE TRIGGER`
- 例外处理：`SIGNAL`
- 循环结构：`LOOP`、`REPEAT`、`WHILE`
- 流程控制：`IF`、`ELSEIF`、`CASE`、`LEAVE`、`ITERATE`

这说明你已经不是只会写简单查询的人了，而是已经碰到 **MySQL 的核心编程部分** 了。

---

# 3. DDL：数据库、表、字段、约束

DDL 是 **数据定义语言**，主要管“结构”，不管“数据内容”。

## 3.1 创建数据库

你写过：

```sql
CREATE DATABASE stu_course0134;
SHOW DATABASES;
SHOW CREATE DATABASE stu_course0134;
USE stu_course0134;
SELECT DATABASE();
```

### 作用
- `CREATE DATABASE`：创建数据库。
- `SHOW DATABASES`：查看有哪些数据库。
- `SHOW CREATE DATABASE`：查看数据库创建语句。
- `USE`：切换数据库。
- `SELECT DATABASE()`：查看当前正在使用的数据库。

### 复习重点
- `USE` 之后，后续建表、查表默认都在这个库里。
- `SELECT DATABASE()` 是考试里很常见的小点。

---

## 3.2 创建表

你写过类似：

```sql
CREATE TABLE stu0134 (
	sno CHAR(10) PRIMARY KEY,
	sname CHAR(10) NOT NULL,
	sgender ENUM('男', '女') NOT NULL,
	sage INT,
	smajor CHAR(15) NOT NULL
);

CREATE TABLE course0134 (
	cno CHAR(10) PRIMARY KEY,
	cname CHAR(20),
	credit INT
);

CREATE TABLE sc0134 (
	sno CHAR(10),
	cno CHAR(10),
	score INT CHECK (score BETWEEN 0 AND 100),
	PRIMARY KEY (sno, cno),
	FOREIGN KEY (sno) REFERENCES stu0134(sno),
	FOREIGN KEY (cno) REFERENCES course0134(cno)
);
```

### 这里体现了什么

#### 1）字段类型
- `CHAR(n)`：定长字符串
- `INT`：整数
- `ENUM('男','女')`：枚举类型，只能从给定值里选

#### 2）约束
- `PRIMARY KEY`：主键
- `NOT NULL`：不能为空
- `CHECK`：检查约束
- `FOREIGN KEY`：外键

#### 3）复合主键
`sc0134` 里用的是：

```sql
PRIMARY KEY (sno, cno)
```

这表示 `sno + cno` 这个组合唯一，常用于“选课表”这种关系表。

### 复习重点
- 学会区分：
  - **单字段主键**
  - **复合主键**
  - **外键**
- `score BETWEEN 0 AND 100` 是“范围合法性”检查。

---

## 3.3 修改表结构

你写过：

```sql
RENAME TABLE stu0134 TO student0134;
ALTER TABLE student0134 MODIFY sname CHAR(20) UNIQUE NOT NULL;
ALTER TABLE student0134 ADD CONSTRAINT chk_sage CHECK (sage BETWEEN 1 AND 200);
ALTER TABLE course0134 MODIFY cname CHAR(20) NOT NULL;
ALTER TABLE course0134 ADD cpno CHAR(10) AFTER cname;
ALTER TABLE sc0134 DROP FOREIGN KEY sc0134_ibfk_1;
ALTER TABLE sc0134 DROP FOREIGN KEY sc0134_ibfk_2;
```

### 常见操作
- `RENAME TABLE`：改表名
- `ALTER TABLE ... MODIFY`：修改字段类型或约束
- `ALTER TABLE ... ADD`：增加字段/约束
- `ALTER TABLE ... DROP FOREIGN KEY`：删除外键

### 你这里的重点
#### `MODIFY`
用于改字段定义，比如长度、类型、约束。

#### `ADD CONSTRAINT`
给字段增加命名约束，便于后续管理。

#### `AFTER`
用于控制字段位置。  
比如：

```sql
ADD cpno CHAR(10) AFTER cname;
```

表示把 `cpno` 放在 `cname` 后面。

---

## 3.4 查看结构

你写过：

```sql
DESC student0134;
SHOW CREATE TABLE student0134;
SHOW TABLES;
```

### 作用
- `DESC 表名`：查看字段结构
- `SHOW CREATE TABLE`：看完整建表语句
- `SHOW TABLES`：查看当前库中的所有表

### 复习重点
考试里常考：
- `DESC` 看“字段层面”
- `SHOW CREATE TABLE` 看“完整定义”

---

## 3.5 删除表

你写过：

```sql
DROP TABLE SC_34;
```

### 作用
删除整张表，表结构和数据都会没。

### 注意
- `DROP TABLE` 很彻底
- 如果只是清空数据，不一定要删表

---

# 4. DML：插入、修改、删除

DML 是 **数据操作语言**，管的是“表里的数据”。

## 4.1 插入数据

你写过：

```sql
INSERT INTO sstu VALUES ('202409614', '哈桑', '女', 20, '应数');
```

以及：

```sql
INSERT INTO sc0134 VALUES ('202409614', 'c06', 60);
```

### 作用
向表中插入一条记录。

### 复习重点
- `VALUES(...)` 的顺序必须和表字段顺序对应
- 如果表字段很多，最好显式写列名：

```sql
INSERT INTO sstu (sno, sname, sgender, sage, smajor)
VALUES ('202409614', '哈桑', '女', 20, '应数');
```

这样更安全。

---

## 4.2 修改数据

你文件里有很多 `UPDATE` 相关练习。  
`UPDATE` 一般结构是：

```sql
UPDATE 表名
SET 字段1 = 新值, 字段2 = 新值
WHERE 条件;
```

### 复习重点
- **没有 `WHERE` 会改整张表**
- 这是数据库里最危险的命令之一

---

## 4.3 删除数据

你写过：

```sql
DELETE FROM sc10134
WHERE sno IN (
    SELECT sno FROM (
        SELECT sno
        FROM sc10134
        GROUP BY sno
        HAVING COUNT(*) = 1 AND MAX(score) > 80
    ) AS t
);
```

以及：

```sql
DELETE FROM stu10134
WHERE sage >= 22;
```

### 作用
删除满足条件的记录。

### DELETE 的特点
- 可以带 `WHERE`
- 删除的是“行数据”
- 结构还在

### 复习重点
- `DELETE` 是按条件删行
- `DROP` 是删表
- `TRUNCATE` 是清空表数据（你文件里没重点写，但要会区分）

---

# 5. SELECT：查询的所有常见写法

这一部分是数据库考试的核心。

---

## 5.1 基础查询

你写过：

```sql
SELECT cno, cname FROM course0134;
SELECT * FROM student0134;
```

### 说明
- `SELECT *`：查所有列
- `SELECT 指定列`：只查需要的字段

### 建议
考试和实际开发都更推荐写明确列名，而不是总用 `*`。

---

## 5.2 字段别名

你写过：

```sql
SELECT sno '学号', sname '姓名'
FROM sstu;
```

### 作用
给结果列起别名，输出更友好。

也可以写成：

```sql
SELECT sno AS 学号, sname AS 姓名
FROM sstu;
```

### 复习重点
- `AS` 可省略，但写上更清楚
- 中文别名很常见，考试也常见

---

## 5.3 条件查询 WHERE

你写过：

```sql
SELECT sno, score
FROM sc0134
WHERE score < 60;
```

还有：

```sql
SELECT sno '学号', score '成绩'
FROM sc0134
WHERE score BETWEEN 70 AND 80;
```

### WHERE 常用条件
- `=`
- `<>` 或 `!=`
- `>`
- `<`
- `>=`
- `<=`
- `BETWEEN ... AND ...`
- `IN (...)`
- `LIKE`
- `IS NULL`

---

## 5.4 逻辑运算

你写过：

```sql
WHERE smajor = '计算机' AND sgender = 2;
```

### 逻辑连接
- `AND`：并且
- `OR`：或者
- `NOT`：取反

### 提醒
你这里的 `sgender = 2` 复习时要特别小心。  
因为 `sgender` 是 `ENUM('男','女')`，通常更直观的写法应该是：

```sql
WHERE smajor = '计算机' AND sgender = '女'
```

---

## 5.5 DISTINCT 去重

你写过：

```sql
SELECT DISTINCT smajor
FROM sstu;
```

### 作用
去掉重复值，只保留不同的结果。

### 复习重点
- `DISTINCT` 是对 **查询结果** 去重，不是对原表去重

---

## 5.6 LIMIT 分页

你写过：

```sql
SELECT * FROM sstu LIMIT 1, 4;
```

### 作用
从第 2 行开始，取 4 行。

### 写法理解
```sql
LIMIT 偏移量, 行数
```

例如：
- `LIMIT 0, 10`：取前 10 条
- `LIMIT 10, 5`：跳过前 10 条，再取 5 条

---

## 5.7 ORDER BY 排序

你写过：

```sql
SELECT * FROM sc0134
ORDER BY cno;
```

### 作用
对结果排序，默认升序。

### 常见写法
```sql
ORDER BY cno ASC   -- 升序
ORDER BY cno DESC  -- 降序
```

---

## 5.8 表达式查询

你写过：

```sql
SELECT sname, 2026 - sage
FROM sstu;
```

还有：

```sql
SELECT score / 10 - 5
FROM sc0134;
```

### 说明
SELECT 里不一定只能写字段，也可以写表达式。

### 复习重点
- 表达式可以直接算
- 如果结果想看得更清楚，最好起别名

例如：

```sql
SELECT sname, 2026 - sage AS birth_year
FROM sstu;
```

---

# 6. 聚合、分组、排序、分页

这是很高频的一块。

## 6.1 聚合函数

你写过很多聚合函数，比如：

- `COUNT(*)`
- `AVG(score)`
- `MAX(score)`
- `MIN(score)`
- `SUM(...)`

### 作用
对一组数据进行统计。

### 常见聚合函数
- `COUNT`：计数
- `AVG`：平均值
- `SUM`：求和
- `MAX`：最大值
- `MIN`：最小值

---

## 6.2 GROUP BY 分组

你写过：

```sql
SELECT cno, cname, ROUND(AVG(score), 5)
FROM sc0134 NATURAL JOIN course0134
GROUP BY cno, cname;
```

### 作用
把数据按某个字段分组后，再做统计。

### 规则
- `GROUP BY` 后面写分组依据
- `SELECT` 里如果出现非聚合列，通常要写在 `GROUP BY` 中

---

## 6.3 HAVING 过滤分组结果

你写过：

```sql
HAVING COUNT(*) = 1 AND MAX(score) > 80
```

### 区别
- `WHERE`：过滤原始行
- `HAVING`：过滤分组后的结果

### 记忆方法
- **先分组，再 HAVING**
- **先筛行，再 WHERE**

---

## 6.4 ROUND 四舍五入

你写过：

```sql
ROUND(AVG(score), 5)
```

### 作用
保留小数位数。

格式：
```sql
ROUND(数值, 小数位数)
```

---

# 7. 连接查询与子查询

---

## 7.1 JOIN 连接查询

你写过：

```sql
SELECT sstu.sno, sstu.sname, AVG(sc0134.score)
FROM sstu
JOIN sc0134 ON sstu.sno = sc0134.sno
GROUP BY sstu.sno, sstu.sname;
```

### 作用
把两个表按条件拼起来。

### 常见连接
- `INNER JOIN` / `JOIN`：只保留匹配成功的记录
- `LEFT JOIN`：左表全保留
- `RIGHT JOIN`：右表全保留
- `CROSS JOIN`：笛卡尔积

---

## 7.2 NATURAL JOIN 自然连接

你写过：

```sql
FROM sstu NATURAL JOIN sc0134
```

### 作用
自动按两个表中同名列连接。

### 复习提醒
- 方便，但不够安全
- 如果同名字段太多，可能连错

---

## 7.3 CROSS JOIN 笛卡尔积

你文件里有注释：

```sql
-- SELECT * from course0134 c1 cross join course0134 c2;
```

### 作用
一个表的每一行和另一个表的每一行全部组合。

### 特点
结果会非常大，通常只在特定场景使用。

---

## 7.4 子查询

你写过很多嵌套查询，例如：

```sql
DELETE FROM sc10134
WHERE sno IN (
    SELECT sno FROM (
        SELECT sno
        FROM sc10134
        GROUP BY sno
        HAVING COUNT(*) = 1 AND MAX(score) > 80
    ) AS t
);
```

### 作用
一个查询嵌套在另一个查询里。

### 常见用途
- 先筛选出一批结果，再外层继续处理
- 配合 `IN`、`EXISTS`、比较运算符使用

---

## 7.5 EXISTS

你文件里也出现过 `EXISTS` 相关思想。

### 作用
判断子查询是否有结果。

### 记忆
- `IN` 更像“值是否在集合中”
- `EXISTS` 更像“有没有这样的记录”

---

# 8. 视图（VIEW）

你写过很多视图，比如：

```sql
CREATE VIEW stu_info(sno, sname, birth)
AS
SELECT sno, sname, (2026 - sage)
FROM sstu;
```

还有：

```sql
CREATE VIEW s_avg(sno, sname, avg_score)
AS
SELECT sstu.sno, sstu.sname, AVG(sc0134.score)
FROM sstu
JOIN sc0134 ON sstu.sno = sc0134.sno
GROUP BY sstu.sno, sstu.sname;
```

以及：

```sql
CREATE VIEW stu_C01 AS
SELECT sno, sname, score
FROM sstu NATURAL JOIN sc0134
WHERE cno = 'C01';
```

### 视图是什么
视图就是“保存好的查询结果模板”。

### 优点
- 简化复杂查询
- 统一数据口径
- 可以提高可读性

### 特点
- 视图本身不一定存数据
- 更像一张“虚拟表”

### 复习重点
- `CREATE VIEW`
- 视图字段可以显式命名
- 视图上还可以再套视图

你还写过：

```sql
SELECT * FROM s_avg WHERE avg_score > 90;
```

这说明你已经会把视图当普通表来查询了。

---

# 9. 索引（INDEX）

你写过：

```sql
CREATE TABLE stuinfo(
	sno char(10) PRIMARY KEY,
	sname char(20) NOT NULL,
	ssex ENUM('男','女'),
	sage int,
	smajor char(15),
	INDEX name_index(sname(10))
);
```

还有：

```sql
CREATE INDEX name_index2 ON stuinfo(sname);
ALTER TABLE stuinfo ADD INDEX name_index3(sname);
SHOW INDEX FROM stuinfo;
DROP INDEX name_index2 ON stuinfo;
ALTER TABLE stuinfo DROP INDEX name_index3;
```

### 索引是什么
索引就像书的目录，用来加快查询。

### 常见索引类型
- 普通索引
- 唯一索引
- 主键索引
- 组合索引

### 复习重点
- 索引能加快查询，但会增加插入、更新成本
- 常给经常查询的字段建索引
- `SHOW INDEX FROM 表名` 可以看索引情况

---

# 10. 用户变量、系统函数、表达式

---

## 10.1 用户变量

你写过：

```sql
SET @major = '计算机';
SELECT * FROM sstu WHERE smajor = @major;
```

还有：

```sql
SET @cid = 'C01';
SELECT score FROM sc0134 WHERE cno = @cid;
```

以及：

```sql
SET @c_total = 0;
SELECT COUNT(credit) INTO @c_total
FROM course0134;
SELECT @c_total;
```

### 作用
`@变量名` 是用户变量，常用来：
- 暂存中间结果
- 传递参数
- 存储查询结果

### 复习重点
- 用户变量前面有 `@`
- 可以用 `SET`
- 也可以用 `SELECT ... INTO`

---

## 10.2 常用系统函数

你写过：

```sql
SELECT now();
SELECT version();
SELECT timestampdiff(YEAR, @birth, now()) AS '年龄';
SELECT RIGHT(sno, 1) IN ('7', '9');
```

### 说明
- `NOW()`：当前时间
- `VERSION()`：数据库版本
- `TIMESTAMPDIFF()`：计算时间差
- `RIGHT()`：取右边字符
- `CHAR_LENGTH()`：字符串长度

---

# 11. 存储过程（PROCEDURE）

存储过程是你这份 SQL 里非常重要的一部分。

---

## 11.1 存储过程的基本结构

```sql
DELIMITER &&
CREATE PROCEDURE hellosql()
BEGIN
	SELECT 'Hello MySQL';
END&&
DELIMITER ;
```

### 为什么要改分隔符
因为过程体里面也会用到 `;`，所以要临时把结束符换掉。

### 基本模板
```sql
DELIMITER &&
CREATE PROCEDURE 过程名(参数列表)
BEGIN
	-- SQL 语句
END&&
DELIMITER ;
```

---

## 11.2 最简单的存储过程

你写过：

```sql
CREATE PROCEDURE hellosql()
BEGIN
	SELECT 'Hello MySQL';
END
```

调用：

```sql
CALL hellosql();
```

### 作用
定义一个可反复调用的小程序。

---

## 11.3 带输入参数的过程

你写过：

```sql
CREATE PROCEDURE count_stu_score(
	IN min_score INT,
	IN max_score INT,
	IN cid CHAR(10),
	OUT stu_count INT
)
BEGIN
	SELECT COUNT(*) INTO stu_count
	FROM sc0134
	WHERE cno = cid AND score BETWEEN min_score AND max_score;
END
```

### 参数类型
- `IN`：输入参数
- `OUT`：输出参数
- `INOUT`：既输入又输出

### 复习重点
- `IN` 参数从外面传入
- `OUT` 参数负责把结果带出来
- `SELECT ... INTO` 在过程里很常用

---

## 11.4 过程里的条件判断

你写过：

```sql
IF avg_score >= 60 THEN
	SELECT '及格' AS '课程信息';
ELSE
	SELECT '不及格' AS '课程信息';
END IF;
```

还有：

```sql
CASE
	WHEN age BETWEEN 0 AND 14 THEN SET jieduan = '少年';
	WHEN age BETWEEN 15 AND 64 THEN SET jieduan = '壮年';
	WHEN age >= 65 THEN SET jieduan = '老年';
	ELSE SET jieduan = '无效';
END CASE;
```

### 复习重点
- `IF ... ELSEIF ... ELSE ... END IF`
- `CASE ... WHEN ... THEN ... END CASE`

---

## 11.5 循环：LOOP、REPEAT、WHILE

你写过三种循环，说明这一块已经练得很完整。

### 1）LOOP

```sql
sum: LOOP
	SET total = total + i;
	SET i = i + 1;
	IF i > n THEN LEAVE sum;
	END IF;
END LOOP sum;
```

#### 特点
- 需要自己手动 `LEAVE`
- 适合不确定循环次数的情况

---

### 2）REPEAT

```sql
REPEAT
	SET total = total + i;
	SET i = i + 1;
UNTIL i > n END REPEAT;
```

#### 特点
- 先执行一次，再判断条件
- 类似“直到满足条件才停”

---

### 3）WHILE

```sql
WHILE i <= n DO
	SET total = total * i;
	SET i = i + 1;
END WHILE;
```

#### 特点
- 先判断，再执行
- 适合循环次数清楚的场景

---

## 11.6 LEAVE 与 ITERATE

你写过：

```sql
IF i % 10 = 7 THEN
	SET i = i + 1;
	ITERATE sum;
END IF;
```

### 解释
- `LEAVE`：跳出循环
- `ITERATE`：跳过本轮，进入下一轮

---

## 11.7 你的几个典型过程例子

### 求和过程
```sql
CREATE PROCEDURE sumn(IN n INT)
BEGIN
	DECLARE total INT DEFAULT 0;
	DECLARE i INT DEFAULT 1;
	sum: LOOP
		SET total = total + i;
		SET i = i + 1;
		IF i > n THEN LEAVE sum;
		END IF;
	END LOOP sum;
	SELECT total AS '求和结果';
END
```

### 阶乘过程
```sql
CREATE PROCEDURE fac(IN n INT)
BEGIN
	DECLARE total INT DEFAULT 1;
	DECLARE i INT DEFAULT 1;
	sum: LOOP
		SET total = total * i;
		SET i = i + 1;
		IF i > n THEN LEAVE sum;
		END IF;
	END LOOP sum;
	SELECT total AS '阶乘结果';
END
```

### 跳过某些数字的乘积
```sql
CREATE PROCEDURE multiplyn_skip0134(IN n INT, OUT result BIGINT)
BEGIN
	DECLARE i INT DEFAULT 1;
	SET result = 1;
	IF n < 0 THEN
		SET n = ABS(n);
	END IF;
	WHILE i <= n DO
		IF MOD(i, 10) <> 3 AND MOD(i, 10) <> 5 THEN
			SET result = result * i;
		END IF;
		SET i = i + 1;
	END WHILE;
END
```

### 数位统计过程
```sql
CREATE PROCEDURE count_endby0134(IN n INT)
BEGIN
	DECLARE i INT DEFAULT 1;
	DECLARE c7 INT DEFAULT 0;
	DECLARE c8 INT DEFAULT 0;
	DECLARE c9 INT DEFAULT 0;
	IF n < 0 THEN
		SELECT '请输入正整数！' AS 提示信息;
	ELSE
		WHILE i <= n DO
			IF MOD(i, 10) = 7 THEN
				SET c7 = c7 + 1;
			ELSEIF MOD(i, 10) = 8 THEN
				SET c8 = c8 + 1;
			ELSEIF MOD(i, 10) = 9 THEN
				SET c9 = c9 + 1;
			END IF;
			SET i = i + 1;
		END WHILE;
		SELECT c7 AS '个位数7的个数',
		       c8 AS '个位数8的个数',
		       c9 AS '个位数9的个数';
	END IF;
END
```

---

# 12. 函数（FUNCTION）

函数和存储过程很像，但函数更强调“返回一个值”。

---

## 12.1 函数基本模板

```sql
DELIMITER $$
CREATE FUNCTION is_odd_num(num INT)
RETURNS VARCHAR(10)
BEGIN
	DECLARE result VARCHAR(10);
	IF num % 2 = 0 THEN
		SET result = '偶数';
	ELSE
		SET result = '奇数';
	END IF;
	RETURN result;
END$$
DELIMITER ;
```

### 作用
输入一个参数，返回一个结果。

---

## 12.2 你的几个函数例子

### 判断奇偶
```sql
CREATE FUNCTION is_odd_num(num INT)
RETURNS VARCHAR(10)
BEGIN
	DECLARE result VARCHAR(10);
	IF num % 2 = 0 THEN
		SET result = '偶数';
	ELSE
		SET result = '奇数';
	END IF;
	RETURN result;
END
```

调用：
```sql
SELECT is_odd_num(7);
```

---

### 成绩等级转换
```sql
CREATE FUNCTION convertgrade0134(score INT)
RETURNS VARCHAR(20)
BEGIN
	DECLARE grade VARCHAR(20);
	IF score BETWEEN 90 AND 100 THEN
		SET grade = '优秀';
	ELSEIF score >= 80 AND score < 90 THEN
		SET grade = '良好';
	ELSEIF score >= 70 AND score < 80 THEN
		SET grade = '中等';
	ELSEIF score >= 60 AND score < 70 THEN
		SET grade = '及格';
	ELSEIF score >= 0 AND score < 60 THEN
		SET grade = '不及格';
	ELSE
		SET grade = '请输入0-100的数字';
	END IF;
	RETURN grade;
END
```

调用：
```sql
SELECT convertgrade0134(85) AS '85';
```

---

### 学生综合评级
```sql
CREATE FUNCTION get_student_rating0134(sno_input CHAR(10))
RETURNS VARCHAR(20)
BEGIN
	DECLARE avg_score FLOAT DEFAULT 0;
	DECLARE course_num INT DEFAULT 0;
	DECLARE rating VARCHAR(20);

	SELECT AVG(score), COUNT(*)
	INTO avg_score, course_num
	FROM sc0134
	WHERE sno = sno_input;

	CASE
		WHEN course_num >= 3 AND avg_score >= 90 THEN SET rating = '特优';
		WHEN course_num >= 3 AND avg_score >= 85 THEN SET rating = '优秀';
		WHEN avg_score >= 80 THEN SET rating = '良好';
		WHEN avg_score >= 70 THEN SET rating = '中等';
		WHEN avg_score >= 60 THEN SET rating = '及格';
		ELSE SET rating = '需要努力';
	END CASE;

	RETURN rating;
END
```

调用：
```sql
SELECT sno AS '学号',
       sname AS '姓名',
       get_student_rating0134(sno) AS '综合评级'
FROM student0134;
```

---

## 12.3 函数和过程的区别

### 存储过程
- 可以没有返回值
- 可以有 `IN/OUT/INOUT`
- 更适合做一段业务流程

### 函数
- 必须有返回值
- 更适合做“计算型”工作
- 常放在 `SELECT` 里直接调用

---

# 13. 触发器（TRIGGER）

触发器是你这份 SQL 里最“像程序”的部分。

---

## 13.1 触发器基本结构

```sql
DELIMITER $$
CREATE TRIGGER 触发器名
BEFORE INSERT ON 表名 FOR EACH ROW
BEGIN
	-- 触发时执行的语句
END$$
DELIMITER ;
```

---

## 13.2 BEFORE UPDATE 触发器

你写过：

```sql
CREATE TRIGGER sc_update_check BEFORE UPDATE
ON sc0134 FOR EACH ROW
BEGIN
    IF NEW.score < 0 THEN SET NEW.score = 0;
    ELSEIF NEW.score > 100 THEN SET NEW.score = 100;
    END IF;
END
```

### 作用
在更新成绩前，自动把分数限制在 0~100 之间。

### 关键点
- `NEW`：新值
- `OLD`：旧值
- `BEFORE`：先拦截，再执行

---

## 13.3 BEFORE INSERT 触发器

你写过：

```sql
CREATE TRIGGER check_age_before_insertsc
BEFORE INSERT ON sstu FOR EACH ROW
BEGIN
    IF NEW.sage NOT BETWEEN 0 AND 120 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '年龄必须在0到120之间！';
    END IF;
END
```

### 作用
插入时检查年龄是否合法，不合法就报错。

### `SIGNAL`
`SIGNAL` 是主动抛出错误。

---

## 13.4 插入前检查学号或课程号

你写过：

```sql
CREATE TRIGGER check_consno_before_insertsc
BEFORE INSERT ON sc0134 FOR EACH ROW
BEGIN
    IF NOT EXISTS(SELECT 1 FROM student WHERE sno = NEW.sno)
        OR NOT EXISTS(SELECT 1 FROM course WHERE cno = NEW.cno)
    THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '无效的学号或课程号！';
    END IF;
END
```

### 作用
保证选课表里的学号和课程号都存在于对应表中。

### 复习提醒
你文件里这里有“表名前后不一致”的可能，复习时记得统一成你的真实表名。

---

## 13.5 删除触发器

你写过：

```sql
CREATE TRIGGER stu_sc_delete AFTER DELETE
ON student FOR EACH ROW
BEGIN
    INSERT INTO stu_log
    VALUES(old.sno, old.sname, old.smajor);
    DELETE FROM sc WHERE sc.sno = old.sno;
END
```

### 作用
删除学生后：
1. 把旧数据写入日志表
2. 顺便删除选课表中该学生的选课记录

### 复习重点
- `OLD` 表示被删掉的旧数据
- `AFTER DELETE` 表示删除完成后执行

---

# 14. 你这份 SQL 里值得特别注意的几个点

这部分很重要，因为它能帮你避免考试时写错。

## 14.1 表名不统一
你的文件里出现了几种表名风格：
- `stu0134`
- `student0134`
- `stu10134`
- `sc0134`
- `sc10134`

### 复习建议
考试时一定要先统一表名，不要前后混着写。

---

## 14.2 字段名不统一
你文件中有些地方写的是：
- `score`
- `grade`

### 复习建议
如果表里真正字段叫 `score`，那过程、函数、触发器里也应该一直用 `score`。

---

## 14.3 触发器检查表名
有些触发器里用了：
```sql
FROM student
FROM course
```
但你前面实际建的可能是别的名字。

### 复习建议
触发器最怕“表名写错”，因为它会直接失效。

---

## 14.4 ENUM 和数字比较
你有一处写法类似：
```sql
sgender = 2
```

### 复习建议
如果字段是 `ENUM('男','女')`，尽量直接写字符串：
```sql
sgender = '女'
```

---

## 14.5 过程与函数的边界
你有些练习里过程、函数、调用方式混在一起。

### 记忆方法
- **过程**：偏流程、可有输出参数
- **函数**：偏返回值，可直接放进 `SELECT`

---

# 15. 考试前速背版

这一部分适合临考前快速过一遍。

## 15.1 最常见命令
```sql
CREATE DATABASE
USE
SHOW DATABASES
SELECT DATABASE()
CREATE TABLE
ALTER TABLE
DROP TABLE
DESC
SHOW CREATE TABLE
INSERT
UPDATE
DELETE
SELECT
ORDER BY
GROUP BY
HAVING
LIMIT
```

## 15.2 常见约束
```sql
PRIMARY KEY
FOREIGN KEY
NOT NULL
UNIQUE
CHECK
DEFAULT
```

## 15.3 常见查询关键词
```sql
DISTINCT
BETWEEN
IN
LIKE
IS NULL
AND
OR
NOT
JOIN
NATURAL JOIN
LEFT JOIN
RIGHT JOIN
EXISTS
```

## 15.4 常见函数
```sql
COUNT
AVG
SUM
MAX
MIN
ROUND
NOW
VERSION
CHAR_LENGTH
RIGHT
TIMESTAMPDIFF
```

## 15.5 程序控制
```sql
IF
ELSEIF
CASE
LOOP
LEAVE
ITERATE
REPEAT
WHILE
SIGNAL
```

## 15.6 存储程序相关
```sql
DELIMITER
CREATE PROCEDURE
CALL
CREATE FUNCTION
CREATE TRIGGER
```

---

# 16. 自测题清单

你可以用这些题目检查自己是否真的会了：

1. `DROP TABLE` 和 `DELETE FROM` 有什么区别？
2. `WHERE` 和 `HAVING` 的区别是什么？
3. `PRIMARY KEY` 和 `FOREIGN KEY` 的区别是什么？
4. `JOIN` 和 `NATURAL JOIN` 的区别是什么？
5. `LIMIT 1,4` 表示什么？
6. `COUNT(*)` 和 `COUNT(字段)` 有什么区别？
7. `VIEW` 是什么，为什么说它是虚拟表？
8. 存储过程和函数有什么区别？
9. `NEW` 和 `OLD` 在触发器里分别表示什么？
10. `LEAVE` 和 `ITERATE` 分别有什么作用？
11. `IN`、`OUT`、`INOUT` 三种参数分别是什么意思？
12. `CASE` 和 `IF` 各适合什么场景？
13. `CHECK` 约束一般什么时候用？
14. 为什么过程体里要写 `DELIMITER`？
15. 为什么 `SELECT *` 方便但不推荐总用？

---

# 17. 最后给你的复习建议

你现在最需要的不是再“看更多命令”，而是把这些内容按下面顺序打通：

1. **先会建表和约束**
2. **再会 SELECT 查询**
3. **再会分组、连接、子查询**
4. **再会视图和索引**
5. **最后攻克过程、函数、触发器**

如果你把下面几类命令写熟，数据库考试基本就稳了：

- 建库建表：`CREATE DATABASE`、`CREATE TABLE`
- 查询：`SELECT`、`WHERE`、`GROUP BY`、`HAVING`、`JOIN`
- 程序部分：`CREATE PROCEDURE`、`CREATE FUNCTION`、`CREATE TRIGGER`
- 结构管理：`ALTER TABLE`、`DESC`、`SHOW CREATE TABLE`

---

> 你这份 SQL 其实已经很接近“数据库课程完整实战题库”了。  
> 不是你不会，而是现在需要把它们整理成“看到题就知道该用什么命令”的反射。

